---

# Auto-Detection

When a valid log file is configured, the overlay reads it in real time and reacts to specific in-game events automatically. All auto-detection features can be individually toggled in **Settings → Advanced** or on the **Setup** page.

## How the Log Reader Works

The overlay tails your `latest.log` file continuously, reading each new line as Minecraft writes it. Lines are stripped of Minecraft color codes (§ codes and their Windows-encoding equivalents) before being parsed. This polling happens every second, and it recovers automatically if the file becomes temporarily inaccessible (e.g., during a client reload).

## Auto-Detection Events

### Player Joins — `Auto-add on join`
**Default: On**

When a chat message matching the pattern `[Username] has joined! (X/Y)` appears in the log, the player is automatically added to the overlay list.

The lobby count is also incremented by 1 each time a join is detected, keeping the footer count in sync.

### Player Quits — `Remove on quit`
**Default: On**

When `[Username] has quit! (X/Y)` or `[Username] disconnected!` appears in the log, that player is automatically removed from the list.

The lobby count is decremented by 1.

### Tab-Complete List — `Clear list on tab-complete`
**Default: On**

When you open the chat, type a space, and press Tab (see [Getting Player Usernames](Getting-Player-Usernames)), PikaNetwork outputs a comma-separated list of all players in your game. The overlay detects this as a full lobby snapshot.

When this toggle is **on** (default): the entire current list is cleared and replaced with the detected players.

When this toggle is **off**: only players not already in the list are added. Existing entries are kept.

In both cases, the total lobby count is set to the number of names in the detected list.

> The overlay requires **at least 2 names** in the comma-separated output to recognize it as a lobby list (to avoid false positives from other comma-separated chat messages).

### Final Kill — `Remove on final kill`
**Default: On**

When a chat message containing `FINAL KILL` appears (e.g., `PlayerName was killed by ... FINAL KILL`), that player is removed from the overlay list and the lobby count is decremented.

This keeps your list clean — eliminated players are gone, so their stats are no longer relevant for your current game.

### Missing Players Warning — `Missing players warning`
**Default: On**

When the detected lobby count (set by the tab-complete list) is higher than the number of auto-detected players currently visible in the overlay, a red warning banner appears at the top of the Home page:

> *"X players missing — do the tab-complete trick in-game"*

This is a reminder that some players may have been missed (e.g., they joined before you did, or they joined while the overlay wasn't running). Repeating the tab-complete trick refreshes the full list.

## Interaction with Nick Manager

When any player is auto-detected (join, tab-complete, etc.), the overlay first checks the [Nick Manager](Nick-Manager). If the detected username matches a known nick, the real username is used for the stats lookup instead. The player row shows the nick visually but fetches stats for the real account.

---