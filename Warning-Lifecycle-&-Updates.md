# Warning Lifecycle & Updates 🌪️

SPCBot provides more than just initial alerts; it tracks the entire lifecycle of NWS warnings in real time, from issuance to cancellation.

## 🔬 VTEC Parsing

The bot's intelligence is rooted in **VTEC (Valid Time Event Code)** parsing. Every NWS product contains a VTEC string (e.g., `/O.NEW.KOUN.TO.W.0042.../`) that identifies:
- **Action:** `NEW` (Issuance), `CON` (Continue), `EXT` (Extend), `CAN` (Cancel), `EXP` (Expire).
- **Office:** Issuing WFO (e.g., `KOUN`).
- **Phenomenon & Significance:** `TO.W` (Tornado Warning), `SV.W` (Severe Thunderstorm Warning).
- **ETN:** Event Tracking Number—a unique, stable identifier for that specific storm's lifecycle.

## 🚀 The Low-Latency Pipeline

To ensure sub-10 second delivery, SPCBot uses a dual-path pipeline:
1. **Fast-Trigger (NWWS-OI/IEMBot):** As soon as a raw text product is received, the bot parses the VTEC and posts a "NEW" issuance immediately.
2. **Polling Fallback (NWS API):** The bot polls the NWS API every 30 seconds to catch any products missed by the push feeds and to rehydrate state after a restart.

## 🔄 Real-Time Lifecycle Updates

Unlike basic bots, SPCBot updates its posts as the storm evolves:
- **Continuing Updates (`CON`):** When a warning is continued, the bot posts a concise update note.
- **County-Level Precision:** The bot calculates which counties have been **cancelled** and which are **continuing** in each update (e.g., `(cancels Clarke, continues Jones [MS])`).
- **Severity Tags:** Automatically detects and highlights PDS (Particularly Dangerous Situation), Tornado Emergencies, and Destructive Severe Thunderstorm tags.

## ⏹️ Graceful Cancellations

When a warning expires or is cancelled:
- The bot posts a dedicated **Cancellation Notice**.
- The notice includes a relative timestamp (e.g., `(cancelled 2 minutes ago)`).
- The original issuance post remains as a historical record, but the new notice signals the end of the threat to users.

## 🗺️ Automated Mapping

Every warning post includes an **IEM Autoplot 208** map showing the warning polygon, affected counties, and a storm-relative radar snapshot.

## 🌪️ Watch Cancellation Graphics

The same "no dead air" philosophy applies to SPC Tornado and Severe Thunderstorm **Watches**, not just NWS warnings:
- When a watch is issued (or upgraded during the backfill poll), the bot caches the SPC graphic's local path, keyed by watch number.
- When that watch is cancelled or expires, the cancellation embed reuses the cached graphic instead of re-fetching it live — SPC frequently pulls or replaces the watch graphic shortly after the watch ends, making a live fetch at cancellation time unreliable.
- If no graphic was ever successfully cached for that watch, the bot falls back to the original text-only cancellation message.
- A watch cancelled ahead of its scheduled expiration is labeled "no longer active" and timestamped at the moment of cancellation; a watch that runs its full course is labeled "expired" with the original expiry time.
