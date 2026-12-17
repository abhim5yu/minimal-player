# Minimal Player

An immersive, JSON-only Mochy player inspired by the supplied reference.

## Design (1.2.0)
- Premium: deeper blurred backdrop, larger rounded cover, refined type and lyric hierarchy
- Same controls as before: like, previous, play/pause, next in one row
- No new features added

## Layout
The controls are placed with fixed horizontal offsets inside a `stack`, the technique used by the Ki Ni Natteru community module (by flordelunazul) for its transport controls. No art or code from that module is included.

## Install
Download this repository as a ZIP, then in Mochy open **Settings → Modules → Add a module → Add from a file**, add it and enable it.

Mochy's blur is turned on while the module is enabled. If another enabled look turns blur off, move Minimal Player above it.

## Notes
Mochy draws the player using its native module blocks; this repository contains no app code or scripts. Lyrics display when Mochy has synced lyrics available.

The manifest follows the [Mochy module documentation](https://mochy.fun/wiki/).
