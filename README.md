# OTOMIG soundtrack

The music for [OTOMIG](https://github.com/alexandrosgavrilis/otomig), served from https://alexandrosgavrilis.github.io/otomig-music/ so the game's own repository stays small. The game streams one song at a time and chooses it by how much transport the player provides for the size of their region: a bassline for a new network, then the instruments, then the full tracks.

**Generated — do not edit by hand.** Everything here is written by `tools/build-music.js` in the game's repository, from the original recordings and `music/soundtrack.json` there.

- `manifest.json` — every song, its credits, its gain and its file for each tier it plays in.
- `tracks/` — the files, 128 kbps constant-bitrate mp3.
- [ATTRIBUTION.md](ATTRIBUTION.md) — who made each track and its licence. **Each file is under its own licence**, not one for the whole repository.
