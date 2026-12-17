# Minimal Player

A JSON-only Mochy custom player module. Version 2.0.1 recreates the supplied Churchyard-inspired reference with a near-black canvas, centered flowing lyrics, orange playback control, circular artwork, subtle circular artwork rim, and a seek control.

## Design (2.0.1)

- Near-black full-screen player with Mochy's native header and menu
- Artist and title centered above a translucent lyrics panel
- Previous, orange play/pause, and next controls
- Large circular album artwork with a fine outer rim
- Like and song-menu controls over the artwork
- Native seek control, synced lyrics, and animated cover support where available

## Install

Download this repository as a ZIP, then in Mochy open **Settings → Modules → Add a module → Add from a file**, add it and enable it.

The module selects its own player style while enabled. If another look changes the same player-related settings, move Minimal Player above that look in the Modules list.

## Notes

Mochy renders the screen using its native module blocks; this repository contains no app code or scripts. Lyrics appear when Mochy has synced lyrics available.

Mochy's documented progress block supports line, thick, pill and thin seek styles. The reference's circular seek track is therefore represented by a fine circular artwork rim, while the actual seek control remains a native thin bar. Mochy's documented button actions include like but not dislike; the left-side secondary button opens the song menu.

The manifest follows the [Mochy module documentation](https://mochy.fun/wiki/).
