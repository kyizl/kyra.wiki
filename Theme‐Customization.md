---

# Theme Customization

The full theme editor is accessible via **☰ Menu → Theme**.

The Theme page has two tabs: **Background** and **Colors**.

---

## Background Tab

### Background Type

Three background modes are available. Click the type button to switch:

#### Solid
A single flat color fills the background.

- **Color** — click the color swatch or type a hex code (e.g. `#06091a`) to change the color.
- **Opacity** — drag the slider from 0% (fully transparent) to 100% (fully opaque). This controls how see-through the overlay is.

#### Gradient
A linear gradient background with full control over direction and color stops.

- **Direction** — 8 arrow buttons set the gradient angle.
- **Color stops** — each stop has a color swatch and a position slider (0–100%). Click the swatch to pick a color. Drag the slider to reposition the stop.
  - **+ Add Stop** — adds a new color stop after the last one.
  - **✕** — removes a stop (minimum 2 stops required).
- **Opacity** — overall opacity of the gradient.
- A live **gradient preview bar** shows how the gradient looks with current settings.

#### Image
Uses a local image file as the background.

- **Choose local image…** — opens a file picker. Supported formats: PNG, JPG/JPEG, GIF, WebP, BMP. The image is embedded directly into the overlay (stored as base64), so the original file can be moved or deleted afterward.
- **Image opacity** — controls how visible the background image is.
- **Overlay opacity** — controls the transparency of the dark overlay layer placed on top of the image (useful for keeping stats readable).
- Click **✕** next to the filename to remove the image.

### Background Preview

A small preview panel at the bottom of the Background tab shows how the current background will look, with a sample player row for context.

---

## Colors Tab

### Interface Colors

These colors control the overlay's UI:

| Color | What It Affects |
|-------|----------------|
| **Accent** | Buttons, active states, progress indicators |
| **Accent Light** | Active text, sort indicators, highlights |
| **Border** | All dividing lines and card borders |
| **Text Primary** | Main text (player names, values) |
| **Text Secondary** | Labels, subheadings |
| **Text Muted** | Placeholder text, hints, minor labels |
| **Nick Color** | Color of nicked player name indicators |
| **Good Stat** | Color for positive indicators (high stats, valid status) |
| **Bad Stat** | Color for negative indicators (errors, warnings) |

### Rank Colors

Individual colors for each PikaNetwork rank displayed in the Name column:

Owner, Developer, Manager, Admin, Sr. Mod, Moderator, Helper, Trial, YouTuber, Champion, Titan, Elite, VIP.

Each has a color swatch and a hex input field.

---

## Resetting the Theme

Click the **Reset** button at the bottom of the sidebar to restore all theme settings (background and all colors) to their defaults. This cannot be undone.

---