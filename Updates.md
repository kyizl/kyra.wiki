---

# Updates

THEBOIS Overlay includes a built-in auto-updater. It checks for new versions automatically and can download and install them without any manual effort.

## Auto-Update on Launch

When **Auto-update on launch** is enabled (default: **on**), the overlay silently checks for a new version every time it starts. If a newer version is available, it begins downloading in the background immediately.

## What Happens During an Update

The update process happens in stages:

1. **Checking** — the overlay contacts GitHub Releases to compare the current version against the latest.
2. **Update found** — a message appears in Settings showing the new version number.
3. **Downloading** — the installer downloads in the background. A download percentage is shown in Settings.
4. **Downloaded** — once the download completes, the overlay waits **3 seconds**, then **automatically closes, runs the installer silently, and restarts itself**. You do not need to do anything — the application handles the entire process on its own.

> **Important:** When an update is downloaded, the overlay will close on its own after a few seconds. This is intentional. It will reopen automatically once the new version is installed. Do not be alarmed if the overlay disappears unexpectedly — it will come back.

## Manual Update Check

In **Settings → Advanced → Updates**, you can trigger an update check manually at any time by clicking **Check now**.

The status text next to the button shows the current state:

| Status | Meaning |
|--------|---------|
| *Click to check for updates* | No check has been run yet this session |
| *Checking for updates…* | Currently contacting the update server |
| *You are on the latest version* | No update available |
| *Update available: vX.X.X* | A new version was found and is being downloaded |
| *Downloading… XX%* | Download in progress |
| *vX.X.X downloaded* | Ready to install |
| *Update error: [message]* | Something went wrong — try again or download manually |

## Manual Install

If for any reason the update doesn't install automatically, a **Restart and install** button appears in Settings once the download completes. Clicking it triggers the installation immediately (same as the automatic 3-second trigger — the app will close, install, and reopen).

## Disabling Auto-Updates

Toggle **Auto-update on launch** off in **Settings → Advanced** if you want to manage updates manually. The overlay will not check for or download updates at startup. You can still use the **Check now** button to check manually whenever you want.

> It is recommended not to disable this feature, as support is only available for the latest version.

---