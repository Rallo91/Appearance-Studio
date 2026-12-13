# Appearance Studio for Spicetify

**Made by @Rallo91**

### About the development

Appearance Studio started as a personal project and was developed with substantial assistance from ChatGPT for code generation, debugging, optimization and documentation. Visual design decisions, testing and project maintenance are handled by **_@Rallo91_**.

The project is open-source, and constructive feedback and contributions are welcome.

[Español](README.es.md)

A floating visual customization editor for Spotify desktop. Includes live background and accent controls, panel opacity, lyrics styling, screen-specific settings, automatic navigation, and JSON presets. Supports independent wallpapers without requiring Hazy.

## Installation
1. Install Spicetify and choose **one** language folder.
2. Copy `appearance-studio.js` to the Spicetify Extensions folder (Windows: `%APPDATA%\spicetify\Extensions`). The `.txt` copy contains the same code.
3. Run:

```sh
spicetify config extensions appearance-studio.js
spicetify apply
```

4. Open the palette icon or press Alt + Shift + A.

Disable overlapping custom CSS if it causes conflicts. Use the main menu to choose a screen, then adjust its controls. The editor saves locally; export presets before clearing Spotify data. Both languages use the same settings format. Spotify updates may affect selectors or automatic navigation. Windows is the development platform; other platforms are not verified.

Independent community extension; not affiliated with Spotify or Spicetify. See LICENSE.

## Changes in v1.0.1

- Fixed right sidebar overlap in full-screen lyrics and titles behind the expanded library.
- Fixed image fades and colored backgrounds in mixes and artist radio playlists.
- Rounded video corners.
- Added customizable notifications (background, text, icon, corners, blur and shadow).
- Existing presets remain compatible.
