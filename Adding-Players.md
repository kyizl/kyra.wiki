---

# Adding Players

Players can be added in two ways: **manually** (you type the name) or **automatically** (the overlay reads your log file).

## Manual Adding

Type a username into the **"Add player…"** input field in the header and press **Enter**. The field accepts:
- A single name: `PlayerName`
- Multiple names separated by spaces or commas: `Player1 Player2`, `Player1, Player2`

Names are validated against the Minecraft username format (letters, numbers, and underscores, 1–16 characters). Invalid names are silently ignored.

After pressing Enter, each valid name is immediately added to the list in a *loading* state while the overlay fetches their stats from PikaNetwork. Stats appear within a few seconds.

## Automatic Adding

When **Auto-add on join** is enabled and your log file is configured, the overlay automatically adds any player whose join message appears in the log. You don't need to do anything — just play and the list populates itself.

See [Auto-Detection](Auto-Detection) for the full breakdown of all automatic behaviors.

## What Happens When a Player Is Added

1. The player appears in the list immediately with a loading indicator.
2. The overlay sends two parallel requests to the PikaNetwork stats API — one for their profile and one for their BedWars stats.
3. Results are cached for 60 seconds. If the same player is looked up again within that window, the cached result is returned instantly.
4. Up to 16 stat lookups can happen simultaneously. If more are queued, they wait their turn.
5. Failed requests are retried up to 3 times with increasing delays (1s, 2s, 3s).

## Error States

If a player can't be looked up, their row shows a colored indicator instead of stats:

| Error | Meaning |
|-------|---------|
| **Not found** | No PikaNetwork account exists for that username. They may be nicked — add a nick mapping in the [Nick Manager](Nick-Manager). |
| **Rate limited** | Too many requests were made to the API in a short time. Wait a moment and re-add the player, or refresh by changing the interval/mode. |
| **Network error** | The overlay couldn't reach the API. Check your internet connection. |

## Removing Players

Hover over any player row and click the **✕** button that appears on the right side to remove that player.

## Clearing All Players

Click the **🗑️** (trash) button in the header, or use the **Clear Players** keyboard shortcut if you've set one. This removes all players at once and resets the lobby count.

> **Note:** The player list is always cleared when the overlay starts. It does not persist between sessions.

---