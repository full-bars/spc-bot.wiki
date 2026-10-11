# Tropical Cyclone Auto-Posting 🌀

SPCBot auto-posts National Hurricane Center (NHC) tropical cyclone products as they're issued — no slash command required.

## 📡 Sources

Products are routed from the IEMBot NHC feed, with NWWS-OI (XMPP) and IEMBot botstalk as fallback sources for the same feed, matching the same source-priority pattern used for warnings and outlooks.

## 📄 Supported Products

| PIL | Product |
|---|---|
| `TCP` | Public Advisory |
| `TCD` | Discussion |
| `TWD` | Tropical Weather Discussion |
| `TWO` | Tropical Weather Outlook |
| `TCU` | Update |
| `TCE` | Position Estimate |
| `TCV` | Watch/Warning Summary |

## 📬 Post Format

Each product posts as a short summary embed to the configured channel:
- **Storm type & name detection** (e.g. Hurricane, Tropical Storm, Tropical Depression) parsed from the product text, with a matching emoji indicator.
- **Compact summary** — location, movement, max winds, and pressure — pulled from the product's own "Summary" section and bounded to the next section header, so Watches/Warnings, the full Discussion, and the forecaster's signature don't leak into the channel message. The movement line keeps its speed unit in both NHC shapes — public advisories (`PRESENT MOVEMENT...N OR 360 DEGREES AT 5 MPH...7 KM/H`) and forecast advisories (`PRESENT MOVEMENT TOWARD THE NORTH-NORTHWEST OR 330 DEGREES AT 9 KT`) — so the embed reads e.g. `moving N OR 360 DEGREES AT 5 MPH`, never a bare direction and number.
- **Full raw product text** posted to a discussion thread attached to the message, matching the SPC Outlook/MD thread convention — the channel stays clean, detail is one click away.

## 🎯 Channel Routing

Routing uses the same `.env`-backed fallback chain as every other channel in `config.py`:

```
TROPICAL_CHANNEL_ID → DEV_CHANNEL_ID → HEALTH_CHANNEL_ID → SPC_CHANNEL_ID
```

A runtime override is also supported via the `warning_channel:tropical` state key, independent of any specific slash command. The feature currently defaults to routing through this override to a dev/staging channel while under live validation — set `TROPICAL_CHANNEL_ID` (or clear the override) to route to production.

### Tracker fan-out

Advisory-bearing products (`TCP` Public Advisory, `TCU` Update, `TCE` Position Estimate) are also handed to the Tropical Tracker cog as they arrive, which posts the current storm state to **every channel tracking that cyclone** — not just the raw-product channel. This is what makes the tracker's updates land at issuance time: the NHC cyclones page the tracker polls lags the product feed by ~10 minutes, and hourly position updates used to be invisible entirely.

The storm is identified from the product header's storm ID line (`NWS National Hurricane Center Miami FL  AL092026`) when present, falling back to a name match against the active-storm list. The PIL suffix is deliberately never used — `...AT4` only encodes the basin and a per-basin serial, which does not map onto a storm ID.

## 🚨 Landfall Announcements

When NHC officially reports that a cyclone has come ashore, every channel tracking it (plus the tropical product channel) receives a separate, deliberately loud announcement:

- **Red embed** (`#E74C3C`), titled `🚨 LANDFALL — <name> (<storm ID>) — <place>`.
- **NHC's own words**, quoted verbatim — the all-caps headline (when present) plus the prose sentence from the product, e.g. *"NWS Doppler Radar data indicate that Hurricane Isaias made landfall near Destin, Florida, around 830 PM CDT (0130 UTC)…"*.
- **The numbers**: position, movement, maximum sustained winds, central pressure and issuance time from that product's summary block, with the forecast cone attached and `NHC official • <product ID>` in the footer.
- **Link buttons** under the embed: the same 🛰️ Satellite / 💨 Wind Gusts / 🌀 Pressure zoom.earth links as a routine tracker update, plus a 📋 button opening the official NHC archive page for the product that announced the landfall. (Landfall embeds previously carried no buttons at all.)

Detection (`utils/nhc_landfall.py`) only matches **completed-event** phrasing — `made landfall`, `makes landfall`, `making landfall`, `landfall occurred`, `crossed the coastline`, `came ashore`. Forecast language uses the base verb (`will make landfall`, `to cross the coastline`), which the phrase list omits by construction, and any sentence still carrying a future modal *before* the match (`will`, `expected`, `forecast`, `could`, `may`, `likely`, `to make…`) is rejected — so no pre-landfall advisory, watch/warning boilerplate, or plain mention of "the coastline" can fire an announcement.

A sentence is **also rejected when it carries a future time offset after the landfall phrase** — `in 12 h`, `by 8 AM`, `by 0600 UTC`, `within 24-36 h`. This is what stops a forecast *discussion* from announcing a landfall that has not happened yet: NHC routinely writes sentences like *"all hurricane-regional model runs … all show Simon making landfall in Jalisco in 24-36 h"*, which use completed-event wording for a future event. `DISCUSSION` products stay eligible for landfall detection — that is how NHC first reports many landfalls — but only a statement that the storm *has* come ashore fires an announcement.

Announcements are deduplicated per channel per storm in state (`landfall_announced:channel:{channel}:{storm}`), so a restart, an HA failover, or a later product that repeats the same statement cannot re-announce. Landfall does **not** stop tracking — the storm keeps producing inland hazards and keeps updating until NHC retires or reclassifies it.

## ⚠️ Reliability Notes

- Posting failures (e.g. missing channel permissions) are logged clearly via `utils/discord_send.py`'s `safe_send()`/`safe_create_thread()` helpers rather than blending into generic exception noise.
- A product is only marked as posted (deduplicated) after a **confirmed successful send** — a failed send due to a transient issue is retried on the next poll rather than being permanently skipped.

---

# Tropical Storm Tracker 🛰️

In addition to auto-posting issued products, SPCBot can **track specific active cyclones** and post a status update on each new NHC advisory with forecast and satellite imagery. The first update posts immediately when you subscribe; after that a background loop polls every 30 minutes **and** live advisory products are pushed in as NHC issues them, so an hourly position update reaches the channel at issuance rather than up to ~10 minutes later when the cyclones page catches up.

## Commands

| Command | Description |
|---|---|
| `/nhc storm` | Track a cyclone. Leave `storm` blank to pick from a dropdown of all active storms, or type a name (`Polo`) / ID (`EP172026`) with autocomplete. Optionally choose the satellite product at track time via `satproduct`. Set `threshold` (instead of `storm`) to auto-track by intensity — see **Intensity auto-tracking** below. |
| `/nhc untrack` | Stop tracking a cyclone (dropdown of this channel's tracked storms, or autocomplete). |
| `/nhc tracked` | List cyclones being tracked in this channel. |
| `/nesdis` | Change the NESDIS/STAR satellite product for the channel's tracked storms (or a single storm with `storm`). |

## How It Works

- **Active storm discovery**: the bot parses the NHC cyclones page (`nhc.noaa.gov/cyclones`) for the structured storm list — name, type, advisory number, max winds, pressure, position, movement, and the storm's graphics/satellite URLs — cached for 5 minutes. This avoids deriving advisory identifiers from the storm number, which does not match NHC's actual PIL numbering.
- **Forecast cone**: each update fetches the storm's NHC graphics page (`graphics_{basin}.shtml?cone`) and uses the full-resolution `coneimage` graphic (not the small thumbnail variants).
- **NESDIS satellite**: each update fetches the STAR floater page for the storm and attaches the requested product's **animated loop** (`FloaterGIF{product}`) as a GIF. Loops are ~16 MB natively and posted **full quality** (the boosted upload limit allows up to 100 MB); if Discord still rejects the upload as too large (413), the loop is downscaled with Pillow and the send retried once — if compression fails the update posts without the satellite loop.
- **Attachment order**: each update attaches the **5-day forecast cone first, the satellite loop second** — Discord renders gallery attachments in list order, so the forecast is always read before the imagery. (The cone is deliberately not set as the embed image: Discord hides referenced attachments from the gallery and renders the gallery above the embed, which would put the satellite loop visually first.)
- **Link buttons**: four link buttons sit under the embed — 🛰️ Satellite, 💨 Wind Gusts, 🌀 Pressure (deep-linking to zoom.earth at the storm's current position, 6z regional zoom; model layers open on GFS, switch to ICON or any other model in zoom.earth's UI) and 📋 (the product's own label, see below), which opens the **official NHC text** for the product behind the update. Link buttons never expire (clicking them sends no interaction to the bot), so they stay clickable for the message's lifetime. The three zoom.earth buttons are omitted if NHC's position data is missing or unparseable; the NHC text button does not depend on position and still appears on its own.
- **NHC text button**: the label follows the product type — `Advisory` for public (`TCP`) and intermediate advisories, `Discussion` for forecast discussions (`TCD`), and `NHC Text` for the hourly `TCU`/`TCE` position updates. The URL is the NHC **archive** page when the product is archived there (`public`/`public_a`/`discus`), built from the storm ID and advisory number: `14A` maps to `.../ep202026.public_a.014.shtml` — the intermediate-advisory letter belongs on the *advisory number* and never in the filename, which 404s. `TCU` and `TCE` are not in NHC's archive at all, so those fall back to the IEM mirror (`mesonet.agron.iastate.edu/api/1/nwstext/{product ID}`), which serves any product. The cyclones-page scrape reports the public advisory and carries no product type, so it links to the corresponding `public` archive page.
- **Severity headlines**: updates open with a scannable headline — `CATEGORY 5 HURRICANE`, `MAJOR HURRICANE — Category N` for cat 3+, or `Hurricane (Cat N)` — with winds and pressure bolded (e.g. `💨 **160 MPH** | 🌀 **925 MB**`).
- **Immediate first post**: `/nhc storm` posts the storm's current status right away instead of waiting for the next loop tick.
- **Intensity auto-tracking**: `/nhc storm threshold:<TD|TS|H|MH>` sets a per-channel intensity floor — every active cyclone at or above it (Tropical Depression+, Tropical Storm+, Hurricane+, or Major Hurricane only) is subscribed automatically, with its current status posted immediately and on every subsequent advisory. Imagery defaults to **GeoColor** unless a `satproduct` is chosen with the same command. `threshold: Off` clears the rule and returns the channel to manual tracking; `/nhc tracked` shows the active floor. The rule is stored per channel (`tracker_thresholds:channel:{id}`) in Redis + SQLite, so it survives restarts and HA failover. Enrollment is deliberately one-way: a storm that weakens below the floor keeps updating — only dissipation (cross-checked, below) or a post-tropical transition stops tracking.
- **Post-tropical stop**: when NHC reclassifies a tracked cyclone as `Post-Tropical Cyclone` or extratropical, the bot posts a final notice ("… is now post-tropical") and unsubscribes from that storm in that channel.
- **Satellite products**: `GEOCOLOR` (default), `AirMass`, `Sandwich`, `DayConvection`, `DayNightCloudMicroCombo`, `EXTENT3` (GLM lightning), and IR/visible bands `02`, `07`, `08`, `13`, `14`.
- **Dedup**: each update posts once per distinct advisory state — a fingerprint of position + max winds + pressure + issuance (page and product timestamps are normalized first, so `As of 830 PM CDT Fri Oct 09` and `830 PM CDT Fri Oct 09 2026` are the same state and post once, not twice). Advisory number alone is deliberately not the key: hourly `TCU` position updates carry no advisory number of their own, so keying on it swallowed every hourly update between advisories. Page-scrape posts are additionally held for **20 minutes** after any post, so the slower feed cannot re-announce what the product stream just delivered.
- **Dissipation (cross-checked)**: when a storm leaves the NHC active list, the bot posts a final notice and removes the subscription — but never off a single parse. A notice requires the storm to be missing on **two consecutive update cycles** *and* to be absent from three independent sources: the **NHC RSS feeds** (`index-at/ep/cp.xml`), the **NESDIS GOES floater index**, and **Tropical Tidbits** (`stormhtml.json`). Any source that still lists the storm rescues it immediately — third-party sources can only rescue a storm, never declare one gone. If the sources disagree or a source can't be reached, the check is logged as inconclusive and never counts toward removal. The check still requires an authoritative NHC fetch (HTTP 200), force-refetches past the 5-minute cache for fresh data, and logs a warning if a 200 response parses to zero storms — so a malformed or truncated cyclones page can no longer announce a live storm as dissipated.

## State & Routing

- Subscriptions are stored **per channel per storm** as individual state keys (`tracked_storms:channel:{channel}:{storm}`) in Redis + SQLite, so they survive restarts and HA failover and updates are race-free across instances. Each record also carries the post state used for dedup (`last_etn` for display, plus `fingerprint`, `last_product_id`, `last_post_at` and the chosen `sat_product`).
- Landfall announcements are deduplicated per channel per storm under `landfall_announced:channel:{channel}:{storm}` (value = the product ID that announced it).
- Updates are posted to the channel where `/nhc storm` was invoked (server text channels only).
- `MANAGED_TASK_NAMES` registers the update loop with the bot's watchdog, so a stalled tracker is detected and restarted like other background loops.
