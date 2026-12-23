# Soundings & Hodographs 📈

SPCBot provides automated and on-demand tools for atmospheric analysis, focusing on observed data from the RAOB and VWP networks.

## 🎈 Observed Soundings (`/sounding`)

The `/sounding` command plots RAOB (weather balloon) and ACARS (aircraft) data using **SounderPy**.
- **Location Support:** Accepts 3-letter site IDs (e.g., `OUN`), 4-letter ICAO codes (`KOUN`), or city names (`Norman, OK`).
- **Data Sources:** Automatically tries **IEM**, **Wyoming**, and **GSL** (FSL) in a prioritized hierarchy with circuit-breaker logic.
- **Interactive UI:** Users can select specific times (e.g., `00z`, `12z`) or recent special releases (e.g., `18z`, `20z`) via a dropdown menu.
- **Fast Placeholder + Upgrade:** A minimal Skew-T (temperature, dewpoint, wind barbs) posts within ~1s via **MetPy** on the default thread executor. The message is then upgraded in place with the full SounderPy plot (~55s) once it's ready from the sounding worker pool, falling back gracefully if the fast plot fails.
- **Worker recovery:** A crashed or stuck plot worker is replaced and the plot is tried again. Time spent waiting in the queue does not count against the plot's time limit.
- **Shallow profiles:** Aircraft soundings that stop low still plot. Values that need more height show `NA`.

## 🌪️ Watch-Triggered Soundings

The bot monitors severe weather and posts soundings automatically:
- **Issuance Trigger:** When an SPC Tornado or Severe Tstorm watch is issued, the bot posts soundings from the stations and aircraft nearest the whole watch area.
- **During Watches:** New soundings from the last 6 hours are posted for stations near each active watch. Releases outside `00z` and `12z` are labelled special.
- **Risk Sweep:** On **Moderate** or **High Risk** Day 1 outlooks, the bot posts the newest sounding for each RAOB station inside the polygon, and aircraft profiles (at most one per airport per hour).
- **Retries:** A sounding counts as posted only after Discord accepts it. A sounding that is not published yet, or a failed send, is tried again. After three failed plots it is skipped until a restart.

## 🌀 VWP Hodographs (`/hodograph`)

The `/hodograph` command generates a Vertical Wind Profile (VWP) hodograph for any of 200+ NEXRAD or TDWR radar sites.
- **Real-time Surface Wind:** Automatically fetches the latest ASOS surface observation near the radar to provide an accurate surface-to-1km profile.
- **Parameter Table:** Includes a comprehensive storm-parameter table (Bunkers motion, SRH, Shear) rendered alongside the plot.
- **Location Names:** Displays the city/state alongside the site code (e.g. **KOAX (Omaha, NE)**), backed by a `RADAR_NAMES` mapping covering all 209 NEXRAD and TDWR sites.
- **Library:** Uses the `vad-plotter` library (by Tim Supinie) for high-accuracy VWP binary parsing.

## 🔬 Scientific Stack

These tools rely on a Debian-based scientific Python stack included in the SPCBot Docker image:
- **MetPy:** Atmospheric calculations and skew-T rendering.
- **SounderPy:** Vertical profile data retrieval.
- **Matplotlib & Cartopy:** High-quality scientific visualization.
