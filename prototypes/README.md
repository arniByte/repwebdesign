# Prototypes

Self-contained, no build step. Open `atmosphere-sandbox.html` directly in any browser.

- **atmosphere-sandbox.html** — reproduces the REP shell (sidebar + profile + achievements) using
  the real `--R-*` token subset. Switch wallpaper directions with the URL hash:
  `…/atmosphere-sandbox.html#a` (refined current), `#b` (cyanotype ambient — chosen), `#c` (deep motion).
- **compare.png** — A / B / C side by side.
- **variant-a.png / variant-b.png / variant-c.png** — each direction, full screen.
- **after-final-profile.png** — the chosen direction (B) with locked-card depth + panel elevation,
  i.e. what the production CSS in `design/proposed/` produces.

Rendered with Chromium at 1440×1024 @2x. To re-render, see the snippet in
`design/DESIGN-SYSTEM-NOTES.md` §6.
