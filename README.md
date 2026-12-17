# Minimal Player

An immersive, JSON-only Mochy player inspired by the supplied reference.

## Design
- Portrait-oriented album artwork at the top
- Cover-derived blurred background with a dark veil
- Decorative audio-reactive ring around the cover
- Large song title and flowing synced lyrics
- Artist and album details near the bottom
- Vertical translucent like, previous, play/pause and next controls

## Install
This is a **player module**, so install it as a ZIP/GitHub module rather than using the raw manifest link.

In Mochy, open **Settings → Modules → Add module → Add from GitHub** and enter:

`https://github.com/abhim5yu/minimal-player`

If your Mochy version offers **Add from file**, download the repository ZIP from GitHub and select it.

## Notes
Mochy draws the player using its native module blocks; this repository contains no app code or scripts. The ring is an audio visualizer, not a playback-progress ring. Lyrics display when Mochy has synced lyrics available.

The manifest follows the [Mochy module documentation](https://mochy.fun/wiki/).
