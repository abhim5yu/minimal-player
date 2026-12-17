# Minimal Player

A Mochy custom player module based on the supplied Churchyard reference.

## Design (2.1.3)

- Near-black player canvas and compact native header
- Centered flowing lyrics panel
- Separate previous, orange play/pause and next controls
- Song menu and like controls above the circular cover
- Large circular artwork with an AGSL radial progress track, played arc and white position marker

## Install

Download `minimal-player.mochyymodule.zip` from the GitHub Releases page and import that archive in Mochy through Settings → Modules → Add a module → Add from a file. Do not use the repository source ZIP. The release workflow attaches the installable module archive when a GitHub release is published. Re-importing the same module ID updates the existing module.

## Progress ring

The ring is rendered by `shaders/progress-ring.agsl` as a 352 dp circular shader block layered over the cover. It reads Mochy's documented `progress`, `size` and `density` uniforms. The native linear seek bar is omitted to keep the reference layout clean. The ring is a visual progress indicator; Mochy's player shader blocks do not expose circular touch-seeking.

Lyrics appear when Mochy has synchronized lyrics available. Animated cover playback depends on the current song and source.

Documentation: https://mochy.fun/wiki/.
