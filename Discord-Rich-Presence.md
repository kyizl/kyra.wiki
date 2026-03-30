---

# Discord Rich Presence

The overlay can display your current BedWars session in your **Discord activity status** via Discord Rich Presence (RPC).

## Enabling Discord RPC

Go to **Settings → Advanced**.

When enabled, the overlay connects to your local Discord client via IPC on launch. If Discord isn't open, it retries the connection automatically every **15 seconds**.

## What It Shows

| State | Discord Status |
|-------|---------------|
| **Active** (log events are coming in) | *Playing on PikaNetwork* |
| **Idle** (no log events for 15 seconds) | *Idle* |

## Activity Detection

The overlay considers you "active" whenever a new line appears in your Minecraft log file (any line, not just BedWars events). If no log activity is detected for **15 seconds**, the status switches to Idle. As soon as new log activity arrives, it switches back to "Playing on PikaNetwork" automatically.

## Disconnection & Recovery

If Discord is closed or crashes while the overlay is running, the RPC connection is dropped. The overlay detects the disconnection and schedules a reconnection attempt every 15 seconds until Discord is available again.

---
