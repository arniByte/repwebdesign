# repwebdesign

Design refinement for the REP webapp (app.r3p.xyz). Goal: make the site more beautiful and
clear with **minimum dev effort** — tune the vibe, not the architecture.

## What's here

```
design/
  DESIGN-REVIEW.md          the review: what's good, what changed, why, backlog
  CHANGELOG.md              exact diffs + how to apply (patch or copy)
  DESIGN-SYSTEM-NOTES.md    reference for the REP design system (pull into Claude design)
  atmosphere.patch          git-apply-able patch for the 4 edited files
  proposed/                 ready-to-drop files mirroring the real web/ paths
prototypes/
  atmosphere-sandbox.html   open in a browser; switch variants via #a / #b / #c
  compare.png               A / B / C side by side
  variant-a|b|c.png         the three directions, full
  after-final-profile.png   chosen direction + card tuning, final
.claude/skills/rep-frontend-design/   a reusable skill for REP frontend design work
```

## The change in one line

A token-driven **cyanotype ambient wallpaper** (pure CSS, themeable from `--R-accent`) + light
depth on locked achievement cards + a soft elevation shadow on glass panels. No JS, no DOM, no
component refactors. Chosen direction: **B (cyanotype ambient)**.

Start with `design/DESIGN-REVIEW.md`, apply via `design/CHANGELOG.md`.
