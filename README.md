# Glass Dock Enhancements (Windhawk Mod)

A [Windhawk](https://windhawk.net/) mod that directly enhances the original **[Glass Dock](https://github.com/Nixouuu/glass-dock)** (`Glass Dock.exe` v2.1.1+) on Windows 11 with a reworked Apple Music–style split-screen Music Scene, multi-source synced lyrics with native Arabic RTL support, smoother high-refresh-rate animations, dock auto-hide, scroll-on-dock volume, Windows default volume OSD hiding, elevated-app hover fixes, and analytics blocking.

Every feature and fix is **individually toggleable** in Windhawk's Mod Settings.

## Features

### Apple Music Split-Screen Music Scene & Synced Lyrics
- **Single-pass dynamic backdrop:** Replaces the zoomed-in fullscreen album cover via Direct2D `Clear()` + a cover-extracted dynamic color gradient and ambient glow (automatically skips when a YouTube video clip is playing; Settings & Launchpad are untouched).
- **Left rounded-square album art:** High-resolution active track artwork loaded directly from Windows SMTC with soft drop shadow, subtle glass rim, and centered Track Title & Artist below.
- **Reworked synced lyrics engine:** Fetches synchronized lyrics via **LyricsPlus v2 (Apple Music / Musixmatch / Deezer) → LRCLIB → NetEase** with automatic local disk caching (`%APPDATA%\glass-dock\mod-lyrics-cache\`) so replayed tracks use **0 KB** of data.
- **60fps animations & typography:** Smooth spring-eased scrolling, active-line scale & glow, `Dubai` default font (customizable), and native DirectWrite BiDi/RTL right-alignment for Arabic + LTR left-alignment for English.
- **Un-squished compact clock:** Replaces Glass Dock's oversized horizontally squished `Bahnschrift` clock with a clean compact clock matching the date font (`Segoe UI` Bold by default) in both normal and fullscreen Music Scene modes—customizable in font, weight, width, and size.

### Dock, Animations & Volume Enhancements
- **Smoother dock & app-opening animations:** Raises timer resolution to 1ms, enables DWM MMCSS & `ABOVE_NORMAL` process priority (preventing newly launched apps from starving Glass Dock's opening animation), and adapts Glass Dock's 15ms UI animation timer/sleeps to your display's native refresh rate (e.g., 120Hz/144Hz).
- **Auto-hide dock during Music Scene:** Smoothly glides the dock off the bottom edge while the Music Scene is open and slides it back up when hovering the bottom edge (just like a fullscreen app).
- **Hide Windows default volume OSD slider:** Suppresses Windows 11's built-in `Hardware Confirmator` volume flyout inside `explorer.exe` (without affecting Alt+Tab or Quick Settings) so only Glass Dock's Dynamic Island volume slider appears.
- **Scroll-on-dock volume & middle-click mute:** Scroll over Glass Dock to adjust system volume and middle-click to mute/unmute.

### Compatibility & Privacy Fixes (All Toggleable in Settings)
- **Elevated-app stuck dock fix:** Dynamic `.text` pattern-resolved `WH_MOUSE_LL` forwarding keeps Glass Dock auto-hiding and re-revealing cleanly on bottom-edge hover over Administrator windows (such as Windhawk and Task Manager) across Glass Dock updates.
- **Analytics & telemetry blocker:** Blocks Glass Dock's Aptabase telemetry (`us.aptabase.com`) at `WinHttpConnect` before any DNS or TCP packet leaves your PC, and sets Glass Dock's native `pas-de-stats.txt` opt-out flag in `%APPDATA%\glass-dock\`.

## Installation

1. Install [Windhawk](https://windhawk.net/) and ensure **[Glass Dock](https://github.com/Nixouuu/glass-dock)** is installed.
2. Open Windhawk and click **Create a new mod** (bottom-right).
3. Copy the entire contents of [`glass-dock-enhancements.wh.cpp`](./glass-dock-enhancements.wh.cpp) and paste it into the editor (`Ctrl+A`, `Ctrl+V`).
4. Click **Compile mod**, then **Exit editing mode**.
5. Open the mod's **Settings** tab to enable, disable, or customize any feature or fix.

## Requirements
- Windows 10 / 11 (64-bit)
- [Glass Dock](https://github.com/Nixouuu/glass-dock) (`Glass Dock.exe` v2.1.1+)
- [Windhawk](https://windhawk.net/)

## License
[MIT](./LICENSE)
