# Changelog

## 2026-12-24

### Added
- Milky Way background image (made with Gemini), embedded in `index.html` (still one file; photo export keeps working).
- Darker centre behind the planets, so orbits and labels stay readable.
- README: clickable preview image (`docs/preview.jpg`).

### Changed
- The Nebula slider now sets the strength of the background image; Indigo, Nebula and Ice tint it.
- Fewer drawn stars (500 desktop, 260 mobile), because the image already contains faint ones. The same `seed` gives a different star layout than before.

### Removed
- Procedural Milky Way band and nebula wisps.
