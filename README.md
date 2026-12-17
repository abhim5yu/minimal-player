# Minimal Player

A JSON-only custom player for Mochy.

## Design
- Large square album artwork with sharp corners
- Solid near-black background; no cover-derived blur
- Song title and artist below the cover
- One horizontal control row: red like, previous, play/pause and next
- Native Mochy progress bar and playback actions

## Install from link
In Mochy, open **Settings → Modules → Add module → Add from link** and paste:

`https://raw.githubusercontent.com/abhim5yu/minimal-player/main/manifest.json`

## Notes
This is a player-style module, not a native-code module. Mochy renders the blocks using its own UI components; no signing key or scripts are included.

The manifest follows the [Mochy module documentation](https://mochy.fun/wiki/#modules).
