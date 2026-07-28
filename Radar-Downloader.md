# Radar Downloader 📡

SPCBot includes a high-performance downloader for raw **NEXRAD Level 2** radar data, leveraging the NOAA AWS S3 archive.

## 📥 Quick Start (`/download`)

The `/download` command allows users to retrieve raw radar data for post-event analysis.
- **Site Selection:** Supports all 160+ NEXRAD sites (e.g., `KTLX`, `KOKX`).
- **Time Filtering:** Retrieve data by specific datetime, time range, or the "N most recent" files.
- **Z-to-Z Range:** Supports shorthand for Z-time ranges (e.g., `start: 2200, end: 0030`).

## 📦 Multi-Site & Zipping

- **ZIP Output:** For multi-file requests, the bot automatically zips the data before uploading it to Discord, respecting file size limits.
- **Concurrent Downloads:** Utilizes `aioboto3` for non-blocking, parallel S3 downloads, significantly reducing wait times for large datasets.

## ☁️ S3 Integration

- **Backend:** Pulls directly from the `unidata-nexrad-level2` bucket on AWS S3.
- **Metadata Search:** The bot performs real-time S3 prefix listing to find the exact filenames and timestamps required, ensuring accuracy even across UTC day boundaries.
- **Efficiency:** Downloads are streamed directly to a temporary buffer and then zipped, minimizing disk I/O.

## 🔧 Operator Controls

- **Size Limits:** Operators can configure the maximum number of files per request in `.env` to prevent resource exhaustion.
- **Permissioning:** Access to the downloader can be restricted to specific roles or channels via Discord's native integration settings.

## 🎞️ Historical Radar Loops (`/radarhistory`)

Generates an animated reflectivity GIF for any location and time, without needing to know a radar site code.
- **Location Input:** Accepts city/state, zip code, or coordinates — geocoded via OSM Nominatim.
- **Site Resolution:** Finds the nearest NEXRAD site via the R-tree spatial index.
- **Time Handling:** Converts a local date/time and timezone to UTC automatically.
- **Data Source:** Fetches IEM national composite N0Q reflectivity frames (`frames` × `interval` minutes, default 6 frames at 5-minute spacing, max 30 frames).
- **Size Management:** Frames auto-scale down if the resulting GIF would exceed Discord's 25MB upload limit; temporary files are deleted after upload.

## 🌀 Live NEXRAD Radar Loops (`/radar`)

Renders an animated loop of raw single-site NEXRAD Level II data for a specific site — reflectivity, velocity, dual-pol moments, and derived rotation/debris products — using the `radar_gif` Rust crate (BowEcho's `nexrad_io`/`render2d` for decode and rendering).

- **Site Selection:** 4-letter site ID (`site`), including TDWR sites, with fuzzy-match suggestions for typos.
- **Products (`product`):** Reflectivity, Velocity, Spectrum Width, Differential Reflectivity (ZDR), Correlation Coefficient (CC), Differential Phase (PHIDP), Specific KDP, and PTDS.
- **Zoom (`zoom`):** Storm-Scale (~75km) for resolving couplets/TDS, Regional (~150km, default), Wide (~300km), or Full Range (~460km) — rendered at full resolution via `render2d`'s viewport API rather than a downscaled full-range disk.
- **Frame Count (`frames`):** 2–20 frames, default 6.
- **Mesocyclone/TVS Rotation Detection (`show_rotation`):** On by default. Runs BowEcho's Stumpf/Mitchell algorithm on every frame's velocity/dual-pol moments — independent of whichever product is selected for display — overlaying color-coded circulation markers (weak through TVS) with Vrot labels, and reports the loop's peak Vrot/ΔV (with timestamp) even if it occurred on an earlier frame than the most recent scan.
- **PTDS (Probability of Tornadic Debris Signature):** A `product` choice combining reflectivity, correlation coefficient, and differential reflectivity into a single 0–100% debris-signature confidence score, sampled at each scan's strongest detected couplet and reported scan-by-scan.

> [!WARNING]
> PTDS is explicitly experimental. The embed carries a visible disclaimer — a low score should never be read as ruling out a tornado.
