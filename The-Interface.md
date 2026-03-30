---

# The Interface

## Overview

The overlay is a small, frameless, transparent window that sits on top of all other applications — including your Minecraft window — at all times. It has no standard title bar or window frame.

## Click-Through Behavior

The overlay is designed to be non-intrusive. When your cursor is hovering over empty space in the overlay (the player table area, blank background, etc.), **your clicks pass straight through to the game underneath**. You never need to alt-tab out or move the overlay.

Clicks are *captured* (not passed through) only when your cursor is directly over an interactive element — a button, input field, dropdown, scrollable area, or the edges of the window.

## Resizing

You can resize the overlay by dragging any of its four edges or corners. The cursor changes to the appropriate resize arrow when you hover within 6 pixels of any edge. The overlay enforces a minimum size of **480 × 280 pixels**.

The window automatically adjusts its width when you change the number of active columns, keeping the layout tight.

Suggestion: Before trying to resize, click on the ☰ Menu to lock focus.

## Moving

Drag the **header bar** (the THEBOIS logo area) to reposition the overlay anywhere on your screen. Window position and size are saved automatically and restored the next time you launch.

## The Header Bar

The header is always visible at the top of the overlay. It contains:

### Left Side — Logo & Drag Zone
The THEBOIS logo and wordmark. Click and drag anywhere on this area to move the window.

### Center / Right Side — Controls

| Control | Description |
|---------|-------------|
| **Add player input** | Type a username and press Enter to manually add a player. Accepts multiple names separated by spaces or commas. Visible on all pages except Settings and Setup. |
| **Mode dropdown** | Select the BedWars mode to show stats for: All Modes, Solo, Doubles, Triples, or Quads. Visible on the Home page only. |
| **Interval dropdown** | Select the stat timeframe: Overall, Weekly, Monthly, or Yearly. Visible on the Home page only. |
| **🗑️ Clear button** | Removes all players from the list instantly. Visible on the Home page only. |
| **☰ Menu** | Opens the navigation menu (see below). |
| **— Minimize** | Minimizes the overlay to the taskbar. |
| **✕ Close** | Closes the overlay. |

### Navigation Menu (☰)

Clicking ☰ opens a dropdown menu with navigation links:

| Item | Goes To |
|------|---------|
| **Home** | The player list |
| **Nicks** | The Nick Manager |
| **Theme** | Theme customization |
| **Settings** | All settings |
| **Setup** | Log file setup |
| **Screenshot** | Copies the overlay to your clipboard (menu closes first, then captures) |

## The Home Page

The main view. Shows a table of players with their stats.

### Empty State
When no players are added, a pulsing icon and the message "No players yet — join a game or add players manually" is displayed.

### Warning Banners
Two warning banners may appear at the top of the player list:

**Yellow banner — Log file not configured:**
Appears when the log file path is missing or invalid. Click **Fix →** to go to Setup.

**Red banner — Missing players warning:**
Appears when the overlay detects that fewer players are shown than were reported by the tab-complete list. It prompts you to re-run the tab-complete trick to refresh the list. This banner only appears if **Missing players warning** is enabled in Settings.

### The Footer
When players are present and Integrated Mode is off, a footer bar shows:
- **Player count** — total number of players currently tracked
- **Auto / Total** — how many were auto-detected vs. the full lobby size (only shown after a tab-complete)
- **Avg FKDR** — the average Final Kill/Death ratio across all loaded players, color-coded

## Page Navigation

All pages (Home, Nicks, Theme, Settings, Setup) are accessible via the ☰ menu. Pages transition with a smooth fade animation.

---