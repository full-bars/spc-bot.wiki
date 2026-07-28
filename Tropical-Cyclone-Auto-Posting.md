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
- **Compact summary** — location, movement, max winds, and pressure — pulled from the product's own "Summary" section and bounded to the next section header, so Watches/Warnings, the full Discussion, and the forecaster's signature don't leak into the channel message.
- **Full raw product text** posted to a discussion thread attached to the message, matching the SPC Outlook/MD thread convention — the channel stays clean, detail is one click away.

## 🎯 Channel Routing

Routing uses the same `.env`-backed fallback chain as every other channel in `config.py`:

```
TROPICAL_CHANNEL_ID → DEV_CHANNEL_ID → HEALTH_CHANNEL_ID → SPC_CHANNEL_ID
```

A runtime override is also supported via the `warning_channel:tropical` state key, independent of any specific slash command. The feature currently defaults to routing through this override to a dev/staging channel while under live validation — set `TROPICAL_CHANNEL_ID` (or clear the override) to route to production.

## ⚠️ Reliability Notes

- Posting failures (e.g. missing channel permissions) are logged clearly via `utils/discord_send.py`'s `safe_send()`/`safe_create_thread()` helpers rather than blending into generic exception noise.
- A product is only marked as posted (deduplicated) after a **confirmed successful send** — a failed send due to a transient issue is retried on the next poll rather than being permanently skipped.
