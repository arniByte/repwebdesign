# REP — design review & refinement

*June 2026. Scope: the look, vibe and flow of app.r3p.xyz, refined with minimum dev effort.*

---

## TL;DR (RU)

Дизайн-система REP сильная — токены `--R-*`, glass-панели, superellipse-углы, градиентный
текст. Проблема не в структуре, а в **атмосфере**: весь интерфейс лежит на плоском чёрном с
одной слабой дугой-планетой, поэтому профиль и сетка из 455 ачивок читаются как пустой чёрный
фон, а панелям не на чем «стоять». Твои два рефа (мягкий синий моушн-блюр, плёночное зерно)
показывают ровно то настроение, которого не хватает.

Сделано три точечных изменения, всё на уровне токенов/CSS, **без правок компонентов и JS**:
1. **Обои сайта** — слой «cyanotype ambient»: мягкое cyan-свечение сверху, teal-свечение
   снизу-слева, едва заметная дуга-планета, плёночное зерно. Чисто CSS, темизируется одним
   токеном `--R-accent`.
2. **Заблокированные ачивки** — вместо плоской заливки лёгкий градиент глубины, сетка больше
   не выглядит «стеной серых квадратов».
3. **Glass-панели** — мягкая тень, панели «приподнимаются» над новым фоном.

Всё лежит в `design/proposed/` (готовые файлы) и в `design/atmosphere.patch` (`git apply`).
Прототип со всеми тремя вариантами — `prototypes/atmosphere-sandbox.html`.

---

## TL;DR (EN)

The design system is strong. The gap is **atmosphere, not structure**. Three token-level
changes — a cyanotype ambient wallpaper, depth on locked achievement cards, and a soft
elevation shadow on glass panels — make the whole app feel premium and intentional. No
component refactors, no JS, no per-page work. Restyle the entire wallpaper by editing one
accent token.

---

## 1. The verdict

What's already good (kept untouched):

- **Token architecture.** `web/src/styles/r-tokens.css` is genuinely well-built: atomic HEX
  palette → composite gradients via `rgb(from … )` / `oklch(from …)` → shadcn semantic layer.
  Change one accent, the derived values follow. This is what made a one-token wallpaper possible.
- **Glass panels & superellipse corners.** `repGlassPanel`, `corner-shape: superellipse(1.4)`,
  the gradient-border mask trick — high craft.
- **Type system.** Cyan→white gradient headings, the mono `kicker`, tabular numerals.
- **FAQ page.** Numbered index, scroll-spy, in-answer rank/ref visuals — already on-brand.

The problem, seen across the Profile, Achievements and FAQ screenshots:

- The body is **pure black + one faint `bg-planet.svg` arc**. Large regions (the REP number
  area, the 455-card locked grid) are dead black. The panels are translucent glass but there's
  nothing behind them to be glass *over*, so they read flat.
- The locked achievement cards are near-identical dark-gray boxes → a **wall**, not a collection.
- Net effect: the UI looks *unfinished / a bit "AI-render empty,"* despite a strong system.

Your reference images (cyanotype motion-blur, cold blue light, film grain) point precisely at
the missing mood: atmospheric, analog, alive — but still calm and dark.

## 2. What changed (and why)

Three changes. All token-driven, all reversible, all zero-dev-overload.

| # | Change | File(s) | Why |
|---|--------|---------|-----|
| 1 | **Cyanotype ambient wallpaper** | `r-atmosphere.css` (new), `r-tokens.css`, `globals.css` | Replaces flat black with a layered cyan ambient + film grain. The single highest-leverage move: one fixed layer behind everything, no per-page work. Frosted panels & sidebar now sample it as their backdrop. |
| 2 | **Locked-card depth** | `r-tokens.css`, `AchCard.module.css` | Flat `--R-ach-card-locked` fill → a top-lit→bottom-shaded gradient. The 455-card grid reads as crafted surfaces, not a gray wall. Still clearly "locked". |
| 3 | **Panel elevation** | `r-tokens.css`, `r-panels.css` | A soft shadow (`--R-shadow-panel`) lifts every `repGlassPanel` off the richer background, restoring separation. |

### The wallpaper recipe (variant B — cyanotype ambient)

Painted in `body::before` (ambient) + `body::after` (grain). Six ambient layers, top→bottom:

1. top cyan glow — `--R-accent` @ 0.20α
2. lower-left teal glow — `--R-chart-2` @ 0.12α
3. faint aurora band — accent→accent-soft @ ~0.05α
4. planet arc — `--R-fg` hairline @ 0.05α (replaces `bg-planet.svg`)
5. edge vignette — `--R-bg` @ 0.55α
6. base floor — near-black blue gradient down to `--R-atmo-base`

Grain reuses the existing `public/textures/rep-grain.svg` asset at 4% opacity, `mix-blend-mode: overlay`.

Everything derives from `--R-accent` / `--R-chart-2` / `--R-fg`, so **re-tinting the accent
re-tints the whole wallpaper**. Intensity knobs: `--R-atmo-grain-opacity`, the per-layer alphas
in `--R-atmosphere`, and `--R-shadow-panel`.

## 3. Before / after

- `prototypes/compare.png` — the three directions (A refined, **B chosen**, C deep-motion) side by side.
- `prototypes/variant-b.png` — the chosen direction, full.
- `prototypes/after-final-profile.png` — final, with locked-card depth + panel elevation applied.
- `prototypes/atmosphere-sandbox.html` — open in any browser; switch variants via `#a` / `#b` / `#c`.

All prototypes are built from the **real `--R-*` tokens**, so they predict the production result faithfully.

## 4. Principles followed

- **Atmosphere before elements.** The biggest perceived-quality jump came from the layer behind
  everything, not from touching components. One change, whole-site impact.
- **Token-driven, not hard-coded.** No new magic hex on components; everything flows from existing tokens.
- **Minimal surface area.** 4 small edits + 1 new file. No JS, no DOM, no new dependencies, no per-page work.
- **Reversible.** Delete the `@import`, restore one `body` block → fully back to today.
- **Faithful prototyping.** Decisions were made on rendered screenshots, not guesses.

## 5. QA / risk notes

- **`backdrop-filter`.** Panels/sidebar/inputs already rely on it; the atmosphere is now their
  backdrop (intended). No new dependency — same technique, more to sample.
- **Light theme.** The cyan-on-near-black wallpaper is disabled under `.light` (`content: none`);
  light mode keeps its own palette.
- **Performance.** Pure CSS gradients + one tiny tiling SVG. No canvas, no animation loop, no JS.
  Cheaper than an image wallpaper.
- **Desktop `zoom`.** Atmosphere lives on `body` (outside `.app-shell--scaled`), so it fills the
  viewport 1:1 and isn't double-scaled.
- **Reduced motion.** Honored (the layer is static; the hook is in place if glows ever drift).
- **The retired asset.** `public/img/bg-planet.svg` is no longer referenced but left in place;
  delete later if you want.

## 6. Optional backlog (NOT done — low-effort wins for later)

Listed so you have a roadmap; none of these were changed, to respect "minimal".

1. **Locked-grid density.** 455 locked cards is a long scroll. Consider a "show locked" toggle or
   collapsing locked into a denser mini-grid. (Component change — out of this minimal scope.)
2. **Empty states.** "High-signal followers: 0" etc. could carry one warm line (`voice.md`:
   warm-identity) instead of a bare 0.
3. **Hero kicker on inner pages.** The mono `kicker` ("real recognize real") could anchor more
   section headers for rhythm.
4. **Achievement art for locked tiers.** A single shared faint glyph behind locked art beats an
   empty ring; cheap, big polish.
5. **Accent variants per surface.** The atmosphere supports a `--R-accent` override per route
   (e.g. a faint teal shift on Chats) if you ever want gentle wayfinding.

See `CHANGELOG.md` for exact diffs and how to apply, and `DESIGN-SYSTEM-NOTES.md` for the
reference your Claude design project can pull from.
