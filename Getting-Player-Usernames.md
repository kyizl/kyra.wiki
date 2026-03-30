---

# Getting Player Usernames on PikaNetwork

To populate the overlay with all players in your current BedWars lobby at once, you need to get the list of usernames from the game.

## How to Do It

1. **Join a BedWars game** on PikaNetwork.
2. **Open the chat** (default: press `T` or `/`).
3. **Type a space** — just one single space character: ` `
4. **Press the Tab key.**

Minecraft will return a list of all players currently in your game, separated by commas. This list is printed to the game chat and simultaneously written to your Minecraft log file, which the overlay reads in real time.

The overlay instantly detects this list, clears the current player table (if **Clear list on tab-complete** is enabled), and begins fetching stats for every player in the list.

## Why This Works

The tab-complete output is logged as a chat message and the overlay's log parser recognizes the comma-separated format of player names (with or without rank prefixes like `[VIP]`, `[Titan]`, etc.) as a "who" event — the same event used to populate the full lobby list.

## What the Overlay Does With It

When the list is detected:

- The overlay records the **total lobby count** (used to calculate how many players are missing in the footer and warning banner).
- If **Clear list on tab-complete** is enabled (default: on), all currently tracked players are removed and replaced with the freshly detected list.
- If **Clear list on tab-complete** is off, only players not already in the list are added.
- Stats are fetched for all detected players.

## Tips

- Do this as soon as your BedWars game loads and all players are in the lobby.
- If players join after you've done the tab-complete, they'll be auto-added via the join detection (if **Auto-add on join** is enabled).
- If the **Missing players warning** is on and the footer shows fewer players than expected, simply repeat the tab-complete trick to refresh the list.
- Rank tags (e.g., `[Champion]`) in the tab-complete output are automatically stripped — only the actual username is used for the stat lookup.

---