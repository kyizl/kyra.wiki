---

# Troubleshooting

## Log file shows "Not found" even with the right client selected

The log file path is determined by your operating system's standard app data directory. Some launchers or portable installations put their files in non-standard locations.

**Fix:** Click **Browse** on the Setup page and manually navigate to your client's `logs/` folder to select `latest.log`. Once selected as a Custom path, it will be remembered.

---

## Players aren't being auto-detected on join

**Check these in order:**

1. Go to **Setup** and confirm the log file status shows a green **Valid** dot.
2. Confirm **Auto-add on join** is toggled on in Setup or Settings → Advanced.
3. Make sure you're actually connected to a PikaNetwork BedWars game — the join message must appear in the log file.
4. If you just launched the overlay mid-game, the join messages already happened before the overlay was running. Use the [tab-complete trick](Getting-Player-Usernames) to populate the list.

---

## The tab-complete trick doesn't populate the overlay

- Make sure you're typing a **space** (not `/who` or any other text) before pressing Tab.
- Make sure **at least 2 players** are in your game — the parser requires 2+ names to recognize the output as a lobby list.
- Confirm your log file path is valid (green dot on Setup page).
- Try again — occasionally the tab-complete output doesn't reach the log file quickly. Wait a second and try once more.

---

## A player shows "Not found" but I know they exist

They're likely using a nick. Add a mapping in the [Nick Manager](Nick-Manager) with their in-game nick and real username, then remove and re-add them.

---

## Stats are stale / not updating

Stats are cached for **60 seconds**. After the cache expires, the next lookup for that player fetches fresh data. To force a refresh for all players, change the **Mode** or **Interval** dropdown — this triggers a stats refresh for every loaded player.

---

## The overlay is blocking my mouse clicks in-game

The overlay uses smart click-through logic — clicks pass through to the game when your cursor is over empty space. If click-through isn't working:

- Move the overlay so it doesn't cover frequently clicked areas of the game.
- If you're on an older GPU or using certain display scaling settings, the hit-testing may misfire. Try resizing the overlay or adjusting its position.

---

## The overlay disappeared after a few seconds

This is the auto-updater installing a new version. The overlay will reopen automatically once the update is complete. If it doesn't reopen within a minute or two, launch it manually — the updated version is already installed.

---

## Discord Rich Presence won't connect

- Make sure Discord is running before or while the overlay is open.
- The overlay retries the RPC connection every 15 seconds, so it may take a moment after Discord launches.
- Discord's RPC feature requires the desktop app (not the browser version).

---

## How do I reset everything to defaults?

Go to **Settings → Advanced → Danger Zone** and click **Reset**. This resets all settings to their defaults. Note: this does **not** clear your Nick Manager mappings.

To reset just the theme, go to **☰ → Theme** and click **Reset** in the sidebar.

---

## The overlay window is off-screen

Window position is saved between sessions. If the overlay is positioned outside your current screen bounds (e.g., after disconnecting a monitor), delete the window state file:

- **Windows:** `%APPDATA%\THEBOIS Overlay\window-state.json`
- **macOS:** `~/Library/Application Support/THEBOIS Overlay/window-state.json`
- **Linux:** `~/.config/THEBOIS Overlay/window-state.json`

Then restart the overlay and it will open in its default position.

---

## Screenshot

The screenshot function (☰ Menu → Screenshot) captures the **visible overlay contents** and copies the image directly to your clipboard. Paste it anywhere with Ctrl+V / Cmd+V. The menu closes automatically before the capture to ensure clean output.

---

*Still stuck? Open an issue on the repository and include your OS, client preset, and a description of what's happening.*
