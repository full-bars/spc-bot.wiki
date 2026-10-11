# Welcome to the SPCBot Wiki 🛰️

**SPCBot** is a high-performance, severe weather monitoring Discord bot. Built for enthusiasts and researchers, it delivers near-zero latency alerts, real-time analytics, and automated scientific plots. See the [main repository](https://github.com/full-bars/spc-bot) for current version and releases.

> [!WARNING]
> **Warning and lifecycle tracking features are in Beta.** These features are under active development and should be considered experimental. Always rely on official NWS sources for life-safety decisions.

## 🚀 Key Features

- **Gold-Standard Alerting:** NWWS-OI (XMPP) integration for sub-second latency on NWS products.
- **Warning Lifecycle:** Real-time tracking of `SVR`, `TOR`, and `FFW` warnings including status updates (`CON`, `EXT`, `EXA`).
- **Tornado Dashboard:** Automated damage survey detection, official DAT photo carousels, and local OSM track rendering.
- **Scientific Analysis:** Automated RAOB/ACARS sounding plots, VWP hodographs, and CSU-MLP/WxNext2 AI forecasts.
- **Tropical Storm Tracker:** Subscribe to active NHC cyclones for immediate then per-advisory updates with the 5-day forecast cone, animated NESDIS satellite loops, and one-click links to zoom.earth and the official NHC advisory text.
- **High Availability:** Active/Standby failover with leader election and state synchronization.

## 📖 Wiki Sections

### [Getting Started](Getting-Started)
Learn how to install SPCBot via Docker or systemd, configure your environment, and get the bot online.

### [Core Features](Core-Features)
- **[Alerting & Authority](Alerting-Authority-&-NWWS-OI)**: Hierarchy of data sources and latency advantages.
- **[Warning Lifecycle & Updates](Warning-Lifecycle-&-Updates)**: How VTEC products are parsed and tracked.
- **[Tornado Dashboard & DAT Integration](Tornado-Dashboard-&-DAT-Integration)**: Survey tracking and photo carousels.

### [Scientific Tools](Scientific-Tools)
- **[Soundings & Hodographs](Soundings-&-Hodographs)**: Observed data plotting and auto-posting logic.
- **[Forecast Models](Forecast-Models)**: CSU-MLP, NCAR WxNext2, and SCP graphics.
- **[Radar Downloader](Radar-Downloader)**: Raw NEXRAD Level 2 downloads, historical loops, and live `/radar` GIF loops with mesocyclone/TVS rotation and PTDS detection.
- **[Tropical Cyclone Auto-Posting](Tropical-Cyclone-Auto-Posting)**: NHC advisory/discussion/outlook auto-posting with thread-based full text, plus the **Tropical Storm Tracker** (`/nhc`, `/nesdis`) for tracked-storm updates on each NHC advisory with severity headlines, forecast cone + animated satellite loops, zoom.earth and official NHC text link buttons, and a loud red landfall announcement when a tracked storm actually comes ashore.

### [Advanced Architecture](Advanced-Architecture)
- **[High Availability & Failover](High-Availability-&-Failover)**: Primary/Standby logic and Upstash leases.
- **[State Persistence Model](State-Persistence-Model)**: Hybrid Upstash Redis + SQLite architecture.

### [Reference](Reference)
- **[Slash Command Reference](Slash-Command-Reference)**: Complete guide to bot interactions.
- **[Maintenance & Operations](Maintenance-&-Operations)**: Monitoring tools and admin commands.
- **[Privacy Policy](PRIVACY_POLICY)**: Data collection and usage policies.
- **[Terms of Service](TERMS_OF_SERVICE)**: Usage terms and limitations of liability.
