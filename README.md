# Minimal Player

A Mochy custom player module based on the supplied Churchyard reference.

## Design (2.1.0)

- Fixed near-black player background
- Compact artist/title header with a native close button and Mochy chevron
- Centered translucent lyrics panel with flowing synchronized lyrics
- Separate previous, orange play/pause and next controls
- Song menu and like controls on opposite sides above the cover
- Large circular artwork with a shader-drawn radial progress ring and position knob
- Thin native seek control retained for reliable touch seeking
- Animated cover support when the source provides it

## Install

Download this repository as a ZIP, then in Mochy open **Settings → Modules → Add a module → Add from a file**, select the ZIP, add it and enable it.

The module uses Mochy's native MODULE player style. If another look changes the same global accent or blur settings, move Minimal Player above that look in the Modules list.

## Notes

The layout uses Mochy's documented player blocks. The radial ring is drawn by shaders/progress-ring.agsl using Mochy's playback-progress uniform. The native thin seek bar remains as the touch-seek control because Mochy's built-in progress block only offers line, thick, pill and thin styles; the shader ring itself is a visual progress display.

Lyrics appear when Mochy has synchronized lyrics available. Animated cover playback depends on the current song and source.

Documentation: [Mochy Modules Wiki](https://mochy.fun/wiki/).
