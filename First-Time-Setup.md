---

# First-Time Setup

Before auto-detection works, the overlay needs to know where your Minecraft client writes its log file. This is a one-time step.

## Opening Setup

Click the **☰ menu** (top-right of the overlay) and choose **Setup**, or click the **Fix →** link in the yellow warning banner on the Home screen.

## Selecting Your Client

The Setup page shows a grid of Minecraft client presets. Click your client:

| Preset | Client |
|--------|--------|
| **Standard** | Vanilla Minecraft / TLauncher / Badlion / SK Client / More |
| **Lunar** | Lunar Client |
| **TLauncher** | TLauncher (same path as Standard) |
| **Silent** | Silent Client |
| **Feather** | Feather Client |
| **SK** | SK Client (same path as Standard) |
| **CM** | CM Client |
| **Salwyrr** | Salwyrr Launcher |
| **Badlion** | Badlion Client (same path as Standard) |
| **PvPLounge** | PvPLounge Client |
| **Custom** | Any other client — fill in the path manually |

When you click a preset, the **Path** field below is filled in automatically with the standard log file location for that client.

## Checking the Path

A small status indicator in the top-right of the log file card shows whether the path is valid:

- 🟢 **Valid** — file was found and is readable; auto-detection is active
- 🔴 **Not found** — the file doesn't exist at that path
- ⚪ **Checking…** — being verified right now

If your path shows **Not found**, either select a different preset or use the **Browse** button to locate the file manually. The file you're looking for is always named `latest.log`.

## Custom Path

If your client isn't listed, select **Custom** and either:
- Type or paste the full path into the **Path** field and click away (the field auto-validates on blur), or
- Click **Browse** to open a file picker — navigate to your client's `logs/` folder and select `latest.log`.

## Auto-Detection Toggles

Below the log file card, the Setup page shows quick toggles for auto-detection behavior. These are the same toggles found under **Settings → Advanced**. See [Auto-Detection](Auto-Detection) for a full explanation of each.

## Finishing Setup

Click **Done →** in the bottom-right to return to the Home screen. If the log path is valid, auto-detection is now live.

---