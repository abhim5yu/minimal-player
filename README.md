# Minimal Player

An immersive, JSON-only Mochy player inspired by the supplied reference.

## Design
- Large square album cover over a cover-derived blurred backdrop
- Song title, synced lyrics, artist, album and seek bar
- One horizontal row: red like, previous, play/pause, next

## Version 1.1.0
The controls are now placed with fixed horizontal offsets inside a `stack`, the technique used by the Ki Ni Natteru community module (by flordelunazul) for its transport controls. No art or code from that module is included.

Not yet tested on a device. Remove the old version in Mochy before adding this one.

## Install
This is a **player module**, so install it as a ZIP/GitHub module rather than using the raw manifest link.

In Mochy, open **Settings → Modules → Add module → Add from GitHub** and enter:

`https://github.com/abhim5yu/minimal-player`

If your Mochy version offers **Add from file**, download the repository ZIP from GitHub and select it.

## Notes
Mochy draws the player using its native module blocks; this repository contains no app code or scripts. Lyrics display when Mochy has synced lyrics available.

The manifest follows the [Mochy module documentation](https://mochy.fun/wiki/).
