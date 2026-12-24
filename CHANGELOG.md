# Changelog

## 2026-12-24

### Added
- Depth blur: the background gets softer from Pluto's orbit toward the Sun; everything in front stays sharp. New **Background blur** slider (default 50%), also stored in shared links as `blur`.
- Smooth blue ion-tail beam on comets, and a small glow on distant ones.
- Milky Way background image (made with Gemini), embedded in `index.html` (still one file; photo export keeps working).
- Darker centre behind the planets, so orbits and labels stay readable.
- README: clickable preview image (`docs/preview.jpg`).

### Changed
- Brighter orbit lines in all four palettes, brighter asteroid and Kuiper belts.
- Sharper Milky Way image: 2720×1530 instead of 1248×832 (`index.html` grows from 398 KB to about 1000 KB).
- The Nebula slider now sets the strength of the background image; Indigo, Nebula and Ice tint it.
- Fewer drawn stars (500 desktop, 260 mobile), because the image already contains faint ones. The same `seed` gives a different star layout than before.

### Fixed
- Comet head no longer burns out to a white blob at slow time speeds.
- Comet glow no longer has a straight cut edge when zoomed in.

### Removed
- Procedural Milky Way band and nebula wisps.
