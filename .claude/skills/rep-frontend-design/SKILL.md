---
name: rep-frontend-design
description: >
  Use when doing REP frontend design or UI work — building/restyling pages or components,
  editing the wallpaper/atmosphere, touching design tokens or CSS in web/src/styles, matching
  the brand vibe, or previewing a visual change. Covers the --R-* token system, the glass/panel
  recipes, the cyanotype atmosphere, on-brand UI copy rules, and a Chromium prototype→screenshot
  loop for grounding decisions before editing production CSS.
---

# REP frontend design

REP's web frontend is React 19 + Vike + Tailwind v4, styled by a mature token system in
`web/src/styles/r-*.css` plus per-route CSS Modules. The look: dark cyanotype canvas, cyan
accent, glass panels, superellipse corners, editorial gradient type. Your job is to extend it
without diluting it or piling work on devs.

## Operating principles

1. **Atmosphere before elements.** The biggest quality wins come from the global layer behind
   everything (the wallpaper), not from restyling components. Prefer one token-level change with
   site-wide impact over many component edits.
2. **Token-driven, never hard-coded.** Build new surfaces from the palette via
   `rgb(from var(--R-x) r g b / α)`, `oklch(from …)`, `color-mix(…)`. No fresh hex literals on
   components. Editing one base token must re-flow derivatives.
3. **Minimal surface area.** Smallest diff that achieves the look. No new deps. No JS for purely
   visual effects when CSS will do.
4. **Reversible.** Prefer additive tokens + a single import/line change over invasive rewrites.
5. **Decide on rendered pixels.** Prototype and screenshot before editing production CSS.

## Before you touch anything

Read these (in this repo, or the REP design project):
- `design/DESIGN-SYSTEM-NOTES.md` — token map, recipes, do/don't, copy rules.
- `design/DESIGN-REVIEW.md` — what was changed and why (atmosphere refinement).
- `voice.md` / `positioning.md` — how REP sounds / what it is (for any UI copy).

Key files in `web/`:
```
src/styles/r-tokens.css      atomic palette → composite gradients/shadows → shadcn bridge
src/styles/r-panels.css      repGlassPanel & friends
src/styles/r-type.css        section/stat headings, gradient text
src/styles/r-atmosphere.css  the wallpaper (body::before ambient + body::after grain)
src/app/globals.css          imports the above; body base; light theme; animations
```

## Doing a visual change

1. **Reuse a recipe** if one exists: `composes: repGlassPanel from global;`, `class="kicker"`,
   `rep-text-gradient-stat`, superellipse corners (`corner-shape: var(--R-corner-superellipse)`).
2. **Add a token, not a literal**, when you need a new value; derive it from the palette.
3. **For the wallpaper**, edit `--R-atmosphere` / `--R-atmo-*` in `r-tokens.css`; the layer in
   `r-atmosphere.css` rarely needs touching. To re-tint the whole site, edit `--R-accent`.
4. **Keep light mode sane** — heavy dark-only effects gate on `.light` (`content: none` / reduced).

## Prototype → screenshot loop (Chromium is preinstalled)

Ground every nontrivial visual decision on a rendered image. Do NOT run `playwright install`.

```js
// shot.mjs
import pw from 'playwright';
const { chromium } = pw;
const b = await chromium.launch({ executablePath: '/opt/pw-browsers/chromium' });
const p = await b.newPage({ viewport: { width: 1440, height: 1024 }, deviceScaleFactor: 2 });
await p.goto('file://' + process.cwd() + '/sandbox.html', { waitUntil: 'networkidle' });
await p.screenshot({ path: 'out.png' });
await b.close();
```

- Build the sandbox HTML with the **real `--R-*` token subset inlined** so it predicts production
  (see `prototypes/atmosphere-sandbox.html` for a complete shell + 3 switchable variants via `#a/#b/#c`).
- For A/B/C choices, render each and compose a side-by-side sheet, then let the user pick.
- Only after the image is right, port the CSS into `r-*.css`.

## UI copy (if the change includes text)

Default lowercase; warm-identity tone; no "score"; no "verified [person]" (use "high-REP"/"real");
access not gating; no crypto vocab on consumer surfaces; specifics over abstractions. Full rules
in `voice.md` / `DESIGN-SYSTEM-NOTES.md` §5.

## Don'ts

- No busy gradients, neon overload, mascots, or stock startup illustration.
- Don't reach for the legacy `0,255,136` green glow utilities in `globals.css` — they're old
  prototype leftovers, off-brand for product UI.
- Don't add per-page background images; let the global atmosphere show through glass.
- Don't break the token derivation chain by hard-coding composite colors.
