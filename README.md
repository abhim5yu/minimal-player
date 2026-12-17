# Minimal Player

A JSON-only Mochy player: cover, title, artist, one lyric line, progress bar and a single row of controls.

## Design (1.3.0)
- Minimal: removed the album line and the time labels
- Blurred cover backdrop, rounded cover
- Controls: like, previous, play/pause, next in one row
- No new features

## Install
Download this repository as a ZIP, then in Mochy open **Settings → Modules → Add a module → Add from a file**, add it and enable it.

Mochy's blur is turned on while the module is enabled. If another enabled look turns blur off, move Minimal Player above it.

## Notes
Mochy draws the player using its native module blocks; this repository contains no app code or scripts. Lyrics display when Mochy has synced lyrics available.

The manifest follows the [Mochy module documentation](https://mochy.fun/wiki/).
