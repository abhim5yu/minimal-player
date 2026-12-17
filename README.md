# Minimal Player

An immersive, JSON-only Mochy player inspired by the supplied reference.

## Design
- Large square album cover over a cover-derived blurred backdrop
- Song title, synced lyrics, artist, album and seek bar
- One horizontal row: red like, previous, play/pause, next

## Layout
The controls are placed with fixed horizontal offsets inside a `stack`, the technique used by the Ki Ni Natteru community module (by flordelunazul) for its transport controls. No art or code from that module is included.

## Install
Download this repository as a ZIP, then in Mochy open **Settings → Modules → Add a module → Add from a file**, add it and enable it.

Version 1.1.1 turns Mochy's blur on while the module is enabled. If another enabled look turns blur off, move Minimal Player above it.

## Notes
Mochy draws the player using its native module blocks; this repository contains no app code or scripts. Lyrics display when Mochy has synced lyrics available.

The manifest follows the [Mochy module documentation](https://mochy.fun/wiki/).
