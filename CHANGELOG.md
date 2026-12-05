# Changelog

## 1.1.0

### Changed
- **Large Font Sizes**: the "Use recommended Font Sizes" Style Setting is now called "Large Font Sizes" and is described as an optional setting for mobile, high resolution screens or extra readability. It stays off by default, and anyone who already enabled it keeps it.
- Math now scales with your font size (`1.1em`) instead of a fixed `22px`.
- Default dark design: darker alternate background (`--background-primary-alt`).
- Default light design: external links get their own colours, so they are readable on a light background.

### Fixed
- Hero image in the README no longer looks stretched in Obsidian's theme browser.
- Removed a duplicated Wiki heading rule and added missing semicolons.

### Development
- The theme source is now split into SCSS partials under `src/` (one file per design, plus base, components and fonts). `theme.css` is the compiled output: run `npm install` once, then `npm run build` or `npm run dev`.
- Release workflow updated to the one recommended in the Obsidian docs (`gh release create`).

## 1.0.0

- First release in the Obsidian community theme store.
