---

# Stats & Columns

## Available Columns

The overlay supports the following stat columns. All are pulled from the PikaNetwork BedWars leaderboard API for the selected **mode** and **interval**.

| Column | Full Label | Short Label | Description |
|--------|-----------|-------------|-------------|
| **Name** | Name | N | Player's username, colored by their highest PikaNetwork rank. |
| **FKDR** | FKDR | FK | Final Kill / Death Ratio |
| **WLR** | WLR | WL | Win / Loss Ratio |
| **Wins** | Wins | W | Total wins |
| **Losses** | Losses | L | Total losses |
| **FK** | FK | FK | Total final kills |
| **FD** | FD | FD | Total final deaths |
| **Kills** | Kills | K | Total kills |
| **Deaths** | Deaths | D | Total deaths |
| **KDR** | KDR | KD | Kill / Death Ratio |
| **BB** | BB | BB | Beds broken |
| **BBLR** | BBLR | BB | Bed Break / Loss Ratio |
| **WS** | WS | WS | Highest win streak reached |
| **Played** | Played | GP | Total games played |

## Stat Color Coding

Ratio and count stats are color-coded to help you instantly gauge a player's threat level. Colors range from grey (low) to pink/magenta (extremely high):

| Color | Meaning |
|-------|---------|
| Dark grey | Very low / no stats |
| Light grey | Below average |
| Green | Average |
| Cyan | Good |
| Yellow | Very good |
| Orange | Great |
| Red | Excellent |
| Magenta | Exceptional |

The exact thresholds vary by stat:

| Stat | Thresholds (Grey → Pink) |
|------|--------------------------|
| FKDR | 0 / 1 / 2 / 4 / 7 / 12 / 20 / 35 |
| WLR | 0 / 0.5 / 1 / 2 / 3.5 / 5 / 8 / 12 |
| KDR | 0 / 1 / 2 / 4 / 7 / 12 / 20 / 35 |
| Wins | 0 / 50 / 200 / 500 / 1000 / 2500 / 5000 / 10000 |
| FK | 0 / 100 / 500 / 1500 / 3000 / 7500 / 15000 / 30000 |
| Kills | 0 / 200 / 1000 / 3000 / 7500 / 15000 / 30000 / 60000 |
| BB | 0 / 50 / 200 / 500 / 1200 / 2500 / 5000 / 10000 |
| BBLR | 0 / 0.5 / 1 / 2 / 3.5 / 5 / 8 / 12 |
| WS | 0 / 3 / 7 / 15 / 30 / 50 / 80 / 120 |
| Played | 0 / 100 / 500 / 1500 / 3000 / 7000 / 15000 / 30000 |

## Modes

Stats can be filtered by BedWars mode using the **Mode** dropdown in the header:

| Option | Description |
|--------|-------------|
| All Modes | Combined stats across all modes |
| Solo | 1v1v1v1v1v1v1v1 |
| Doubles | 2v2v2v2v2v2v2v2 |
| Triples | 3v3v3v3 |
| Quads | 4v4v4v4 |

## Intervals

Stats can be filtered by time period using the **Interval** dropdown in the header:

| Option | Description |
|--------|-------------|
| Overall | All-time stats |
| Weekly | Stats from the current week |
| Monthly | Stats from the current month |
| Yearly | Stats from the current year |

Changing the mode or interval triggers a refresh of all loaded players' stats automatically.

## Player Name Column

The Name column shows the player's username colored according to their highest PikaNetwork rank:

| Rank | Color |
|------|-------|
| Owner | Dark red |
| Developer | Red |
| Manager | Dark red |
| Admin | Red |
| Sr. Mod | Teal |
| Moderator | Green |
| Helper | Blue |
| Trial | Light cyan |
| YouTuber | Red |
| Champion | Red |
| Titan | Gold |
| Elite | Light cyan |
| VIP | Light green |
| No rank | Grey |

Staff members (Owner through Trial) are visually sorted above non-staff when sorting by Name.

NOTE: They follow the color coding issued by PikaNetwork.

## Managing Columns

To add, remove, or reorder columns, go to **Settings → Columns**. See [Appearance Settings](Appearance-Settings) for details.

---