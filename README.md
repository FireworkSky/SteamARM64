# SteamARM64

Linux ARM64 runtime downloads for tML Pocket Launcher. The Adreno build targets KGSL devices and uses Zink. It contains no Valve Steam client or games. The launcher downloads Steam separately from Valve.

The launcher pins the archive size and SHA-256. See [Releases](https://github.com/FireworkSky/SteamARM64/releases) for versioned assets.

## Components

- Ubuntu ARM64 packages and their notices in `usr/share/doc` and `usr/share/common-licenses`. Ubuntu source packages are available from [Ubuntu](https://launchpad.net/ubuntu).
- [DroidDeck runtime and Mesa patches](https://github.com/Droid-Deck/DroidDeck/tree/main/tools/ubuntu), [Mesa 26.0.8](https://archive.mesa3d.org/mesa-26.0.8.tar.xz) and [DD-Turnip v0.3.4](https://github.com/Droid-Deck/Drivers-CI/releases/tag/DD-Turnip-v0.3.4). See the license notices shipped in the runtime.

Individual components retain their respective licenses.
