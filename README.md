# Glass Dock Enhancements (Windhawk Mod)

A [Windhawk](https://windhawk.net/) mod that directly enhances the original **[Glass Dock](https://github.com/Nixouuu/glass-dock)** (`Glass Dock.exe` v2.1.1+) on Windows 11 with a reworked Apple Music–style split-screen Music Scene, multi-source synced lyrics with native Arabic RTL support, smoother high-refresh-rate animations, dock auto-hide, scroll-on-dock volume, elevated-app hover fixes, and in-memory analytics blocking.

![Glass Dock Enhancements Music Scene](./assets/preview.jpg)

Every feature and fix is **individually toggleable** in Windhawk's Mod Settings.

## Features

### Apple Music Split-Screen Music Scene & Synced Lyrics
- **Single-pass dynamic backdrop:** Replaces the zoomed-in fullscreen album cover via Direct2D `Clear()` + a cover-extracted dynamic color gradient and ambient glow (automatically skips when a YouTube video clip is playing; Settings & Launchpad are untouched).
- **Left rounded-square album art:** High-resolution active track artwork loaded directly from Windows SMTC with soft drop shadow, subtle glass rim, and centered Track Title & Artist below.
- **Reworked synced lyrics engine:** Fetches synchronized lyrics **only while the Music Scene is open** via **LyricsPlus v2 (`lyricsplus.binimum.org`) → LRCLIB (`lrclib.net`) → NetEase (`music.163.com`)**, sending only the active SMTC track title, artist, and duration. Results are cached inside Windhawk's mod storage folder (automatically removed if you uninstall the mod). Disable **Fetch synced lyrics online** in Settings to keep the split-screen Music Scene with zero network requests.
- **60fps animations & typography:** Smooth spring-eased scrolling, active-line scale & glow, `Dubai` default font (customizable), and native DirectWrite BiDi/RTL right-alignment for Arabic + LTR left-alignment for English.
- **Un-squished compact clock:** Replaces Glass Dock's oversized horizontally squished `Bahnschrift` clock with a clean compact clock matching the date font (`Segoe UI` Bold by default) in both normal and fullscreen Music Scene modes—customizable in font, weight, width, and size.

### Dock, Animations & Volume Enhancements
- **Smoother dock & app-opening animations:** Raises timer resolution to 1ms, enables DWM MMCSS & `ABOVE_NORMAL` process priority (restoring the previous priority on disable/unload), and adapts Glass Dock's 15ms UI animation timer/sleeps to your display's native refresh rate.
- **Auto-hide dock during Music Scene:** Smoothly glides the dock off the bottom edge while the Music Scene is open and slides it back up on bottom-edge hover (DPI-aware).
- **Scroll-on-dock volume & middle-click mute:** Scroll over Glass Dock to adjust system volume (with smooth `WHEEL_DELTA` accumulation for touchpads and high-res wheels) and middle-click to mute/unmute.
- **Tip — Hide Windows 11 volume popup:** If you use Glass Dock's Dynamic Island volume slider and want to hide only Windows 11's built-in volume popup (while keeping brightness, airplane mode, and camera indicators), install **[On-Screen Indicator Position](https://windhawk.net/mods/on-screen-indicator-position)** and set its volume indicator to hidden.

### Compatibility & Privacy Fixes (All Toggleable in Settings)
- **Elevated-app stuck dock fix:** Keeps Glass Dock auto-hiding and re-revealing cleanly on bottom-edge hover over Administrator windows (such as Windhawk and Task Manager) by capturing Glass Dock's `SetWindowsHookExW` hook thread at startup and dispatching mouse updates safely on that UI thread (restart Glass Dock once if enabled while already running).
- **Analytics & telemetry blocker:** Blocks Glass Dock's Aptabase telemetry (`us.aptabase.com`) purely in memory at `WinHttpConnect` before any DNS or TCP packet leaves your PC, without writing any files to disk.

## Installation

1. Install [Windhawk](https://windhawk.net/) and ensure **[Glass Dock](https://github.com/Nixouuu/glass-dock)** is installed.
2. Open Windhawk and click **Create a new mod** (bottom-right), or install it from the official Windhawk catalog once published.
3. Copy the entire contents of [`glass-dock-enhancements.wh.cpp`](./glass-dock-enhancements.wh.cpp) and paste it into the editor (`Ctrl+A`, `Ctrl+V`).
4. Click **Compile mod**, then **Exit editing mode**.
5. Open the mod's **Settings** tab to enable, disable, or customize any feature or fix.

## Requirements
- Windows 10 / 11 (64-bit)
- [Glass Dock](https://github.com/Nixouuu/glass-dock) (`Glass Dock.exe` v2.1.1+)
- [Windhawk](https://windhawk.net/)

## License
[MIT](./LICENSE)
