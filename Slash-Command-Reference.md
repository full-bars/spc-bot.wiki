# Slash Command Reference ⌨️

SPCBot uses Discord Slash Commands for all user interactions. Commands are organized into logical groups.

## 📅 Outlooks & Discussions
| Command | Description | Parameters |
|---|---|---|
| `/spc1` | Get latest Day 1 Convective Outlook images. | `fresh`: Bypass cache |
| `/spc2` | Get latest Day 2 Convective Outlook images. | `fresh`: Bypass cache |
| `/spc3` | Get latest Day 3 Convective Outlook images. | `fresh`: Bypass cache |
| `/spc48` | Get latest Day 4-8 Convective Probability images. SPC issues SWOD48 twice daily (`0900/1000 UTC` + `2130 UTC`). | None |
| `/md` | Show a paginated view of all active Mesoscale Discussions. | None |

## 🚨 Watches & Tornadoes
| Command | Description | Parameters |
|---|---|---|
| `/watches` | List all currently active SPC Tornado and Severe Tstorm watches. | None |
| `/ww` | Alias for /watches — show all currently active SPC watches. | None |
| `/recenttornadoes` | List the most recent confirmed tornado events. | None |
| `/sigtor` | Show significant (EF2+) tornado events from the archive. | None |
| `/archive` | Search the tornado environmental forensics archive. | `radar`, `date` |

## 📊 Analysis & Analytics
| Command | Description | Parameters |
|---|---|---|
| `/sounding` | Plot observed RAOB/ACARS soundings. | `loc`, `time` (optional) |
| `/hodograph` | Generate VWP hodographs for NEXRAD/TDWR sites. | `site` |
| `/verify` | View WFO warning verification metrics (IEM Cow). | `wfo`, `days` |
| `/riskmap` | Generate a heatmap of historical SPC risk categories. | `days` |
| `/topstats` | View leaderboards for WFOs/States. | `by`, `year` |
| `/dayssince` | Check the current streak since the last Tornado Warning. | None |
| `/dailyrecap` | Summary of all warning polygons for a specific day. | `date` |
| `/tornadoheatmap` | Global density map of recent tornado reports. | `days` |

## 🧪 Models & System
| Command | Description | Parameters |
|---|---|---|
| `/csu` | CSU-MLP Machine Learning forecasts. | `product` |
| `/wxnext` | NCAR WxNext2 AI convective hazard forecasts. | None |
| `/wxsummary` | Project WxEye weather briefing (SPC Day 1 risk, WAI, top state, field activity). | None |
| `/scp` | NIU/Gensini Supercell Composite Parameter maps. | `fresh` |
| `/wpc` | WPC Excessive Rainfall Outlooks. | None |
| `/fronts` | WPC Surface Fronts analysis (auto-posts to Weather Chat on change). | None |
| `/download` | Request raw Level 2 Radar data from NOAA S3. | `site`, `time`, `count` |
| `/downloaderstatus` | Check AWS downloader and S3 latency. | None |
| `/radarhistory` | Generate an animated historical radar reflectivity loop for any location and time. | `location`, `date`, `time`, `timezone`, `frames`, `interval` |
| `/radar` | Get a live NEXRAD radar loop for a site, with mesocyclone/TVS rotation and an experimental PTDS debris signature index (0 to 100, not a probability). | `site`, `product`, `frames`, `zoom`, `show_rotation` |
| `/status` | View real-time bot health and connectivity. | None |
| `/taskmgr` | Monitor background loops (Owner-only). | None |
| `/logs` | View a live-streaming console log (Owner-only). | None |
| `/failover` | Manually trigger a node role swap (Owner-only). | `force_hostname` |

## ⚠️ Warning Routing
| Command | Description | Parameters |
|---|---|---|
| `/enablewarnings` | Route a warning type (TOR/SVR/FFW/SPS) to a specific channel (requires Manage Server). | Interactive |
| `/disablewarnings` | Stop posting a warning type and revert to default routing (requires Manage Server). | Interactive |
| `/displaysetup` | Show every posting destination with its channel, its enabled state and any missing permission. | None |

## 🌀 Tropical Cyclone Tracker
| Command | Description | Parameters |
|---|---|---|
| `/nhc storm` | Subscribe this channel to status updates for an active cyclone — first post is immediate, then once per new NHC advisory. Leave `storm` blank for a dropdown of all active storms, or use autocomplete on the storm name/ID. Set `threshold` instead of `storm` to auto-track every active cyclone at or above an intensity floor (TD/TS/H/MH); `threshold: Off` returns the channel to manual-only tracking. | `storm` (optional), `satproduct` (optional), `threshold` (optional) |
| `/nhc untrack` | Stop tracking a cyclone. Leave `storm` blank for a dropdown of this channel's tracked storms. | `storm` (optional) |
| `/nhc tracked` | List all cyclones being tracked in this channel with their last advisory (and the active auto-track threshold, if set). | None |
| `/nesdis` | Set the NESDIS/STAR satellite product for the channel's tracked storms. | `product` (required), `storm` (optional) |

Updates include a severity headline (CATEGORY 5 / MAJOR HURRICANE / Cat N), bolded winds and pressure, then two attachments in order: the NHC 5-day forecast cone first, followed by the selected satellite product's animated loop (GeoColor, Air Mass RGB, Sandwich, Day Convection, Day/Night Cloud, lightning EXTENT3, or IR/visible bands 02/07/08/13/14) as a GIF — full quality by default, auto-compressed and retried if Discord's upload limit rejects it. Each update also carries link buttons: 🛰️ Satellite, 💨 Wind Gusts and 🌀 Pressure on zoom.earth, plus 📋 linking the official NHC text for the product behind the update (`Advisory` for public/intermediate advisories, `Discussion` for forecast discussions, `NHC Text` for hourly `TCU`/`TCE` position updates that NHC does not archive). See [Tropical Cyclone Auto-Posting](Tropical-Cyclone-Auto-Posting) for details.
