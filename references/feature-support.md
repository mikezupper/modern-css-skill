# Modern CSS feature support matrix

**Status as of: 2026-12-18** (verified against web-features 3.51.0 — Chrome
159, Firefox 162, Safari 27.3). Tiers: **A** = Baseline Widely Available (use
unguarded) · **B** = Baseline Newly Available (default choice; guard only if
absence breaks function) · **C** = Limited availability / not all engines
(progressive enhancement with a working fallback; guard with `@supports`
unless the declaration is pure polish that is simply ignored).

Baseline promotion rule of thumb: Newly → Widely 30 months after the last
engine ships. When updating this file, check <https://web.dev/baseline>,
<https://webstatus.dev>, and MDN — and record what moved in
[CHANGELOG.md](../CHANGELOG.md).

## Tier A — Baseline Widely Available

| Feature | Syntax reminder | Replaces |
|---|---|---|
| Grid + named areas/lines | `grid-template-areas`, `[full-start]` lines | float/positioning frameworks |
| **Subgrid** (widely Mar 2026) | `grid-template-rows: subgrid; grid-row: span 3` | JS height equalization |
| Flexbox + `gap` | `display: flex; gap: 1rem` | margin hacks, spacer divs |
| **Container queries (size) + cq units** (widely Aug 2025) | `container-type: inline-size;` `@container (min-width: 400px)`, `cqi/cqb` | ResizeObserver |
| **`:has()`** (widely Jun 2026) | `form:has(input:invalid)` | JS parent-state classes |
| **Native nesting** (widely Jun 2026) | `.card { &:hover {} @container {} }` | Sass/Less |
| `@layer` cascade layers | `@layer reset, tokens, components;` | ITCSS/specificity wars |
| `:is()` / `:where()` | `:where(h1,h2,h3)` — zero specificity | selector duplication |
| Logical properties | `inline-size`, `margin-inline`, `inset-block-start` | `[dir=rtl]` duplication |
| `oklch()` / `oklab()` | `oklch(60% 0.19 255)` | hand-tuned hex ramps |
| `color-mix()` | `color-mix(in oklch, var(--brand) 70%, white)` | Sass lighten/darken |
| **`light-dark()`** + `color-scheme` (widely Nov 2026) | `color: light-dark(#333, #eee)` | dual token sets |
| Gradient interpolation (widely Dec 2026) | `linear-gradient(in oklch, …)` | muddy sRGB midpoints |
| `clamp()` / `min()` / `max()` | `font-size: clamp(1rem, 0.9rem + 0.5vw, 1.3rem)` | JS fluid type |
| Math/trig fns (`round()`/`mod()`/`rem()` widely Nov 2026) | `round()`, `mod()`, `pow()`, `sin()`, `cos()` | precomputed values |
| `aspect-ratio` | `aspect-ratio: 16 / 9` | padding-top hack |
| `<dialog>` + `::backdrop` | `dialog.showModal()` | modal libraries, focus traps |
| `display: contents` | remove wrapper from layout (avoid on buttons/interactive elements — engine a11y bugs remain) | flattening DOM for grid |
| Two-value `display` | `display: inline flex` | ambiguity |
| `overflow: clip` | no scroll container created (`overflow-clip-margin` is Firefox-only → Tier C) | unintended scroll containers |
| `align-content` in block layout (widely Oct 2026) | `align-content: center` on a plain block — vertical centering without flex/grid | wrapper + flex centering |
| Scroll snap | `scroll-snap-type: x mandatory; scroll-snap-align: center` | carousel JS core |
| `scroll-behavior`, `scroll-margin/padding` | smooth anchor nav | `scrollTo` animation JS |
| `inert` (widely Oct 2025) | `<div inert>` | manual tabindex/aria-hidden sweeps |
| `:focus-visible` | keyboard-only focus rings | `:focus` + JS heuristics |
| `:user-valid` / `:user-invalid` (widely May 2026) | post-interaction validation styling | touched-state JS |
| `contain-intrinsic-size` (widely Mar 2026) | `contain-intrinsic-size: auto 500px` (pairs with Tier B `content-visibility`) | scrollbar jumps |
| `contain` | `contain: layout paint` | manual perf isolation |
| `lh` / `rlh` units (widely May 2026) | `margin-block: 1rlh` | line-height math |
| `@counter-style` (widely Mar 2026) | custom list numbering | list-style images/JS |
| **`text-wrap: balance`** (widely Nov 2026) | headings | balance-text libs |
| `:state()` (widely Nov 2026) | custom-element states | class toggling |
| `prefers-reduced-motion` / `prefers-color-scheme` / `prefers-contrast` | media features | UA sniffing |
| Individual transforms | `translate`, `rotate`, `scale` properties | transform string composition |
| `linear()` easing (widely Jun 2026) | `transition-timing-function: linear(0, 0.6 30%, 1)` — springs/bounces | JS spring libraries |
| `conic-gradient()` | pie/rings | canvas/SVG |
| `mask-image` / `clip-path` (basic) | vignettes, shapes | PNG cutouts |
| `image-rendering` (widely 2024) | `pixelated` for pixel art, QR codes | canvas scaling |
| CSS custom properties | `--token` + `var()` | preprocessor variables |
| `zoom` (widely Nov 2026) | layout-affecting scale | transform+layout hacks |

### Tier A additions — viewport, device & media adaptation

| Feature | Syntax reminder | Replaces |
|---|---|---|
| **Dynamic viewport units** | `dvh`/`svh`/`lvh` (+ `dvi`/`dvb` logical): `min-block-size: 100dvh` | `window.innerHeight` JS, the iOS `100vh` bug |
| **Safe-area insets** | `padding-block-end: env(safe-area-inset-bottom)` (+ `viewport-fit=cover` meta) | notch/home-bar hacks |
| **Interaction media queries** | `@media (hover: hover) and (pointer: fine)` — never show hover-only affordances on touch | touch-detection JS |
| `@media (resolution)` + `image-set()` | `background-image: image-set("a.avif" type("image/avif"), "a.png" 2x)` | JS retina swapping |
| Wide gamut: `color(display-p3 …)` + `@media (color-gamut: p3)` | richer-than-sRGB accents on capable screens | — |
| `@media (dynamic-range: high)` | HDR-aware effects | — |
| `overscroll-behavior` | `contain` / `none` — stop scroll chaining in drawers/modals. Works in every engine on *scrollable* containers; Baseline data flags it only because Safari still ignores it on scroll containers with nothing to scroll | scroll-lock JS |
| `touch-action` | `manipulation` — kills 300ms-delay/double-tap-zoom on controls | fastclick-era JS |
| `caret-color` | caret control | — |
| Print: `break-inside: avoid`, `@media print` | real print styles (`@page`, `print-color-adjust` are Tier B) | print-view pages |

### Tier A additions — typography & text

| Feature | Syntax reminder | Replaces |
|---|---|---|
| **Variable fonts** | `font-variation-settings`, `font-weight: 100 900` ranges, `font-optical-sizing: auto` | multiple font files |
| **`font-palette` + `@font-palette-values`** (widely May 2025) | recolor COLRv1 color fonts | image logotypes |
| Line clamping | `display: -webkit-box; -webkit-box-orient: vertical; -webkit-line-clamp: 3; overflow: clip` (Baseline); unprefixed `line-clamp` is not in any stable engine yet | JS truncation |
| `background-clip: text` | gradient/image-filled headlines (`color: transparent`). Firefox has edge-case bugs (`background-attachment: fixed`, multi-layer backgrounds) — keep it to a single plain gradient | SVG text effects |
| `hyphens: auto` (needs `lang` attr) | justified/narrow-column prose | soft-hyphen insertion |
| `:nth-child(An+B of S)` (widely Nov 2025) | `:nth-child(2 of .visible)` | JS index recalculation |
| `:focus-within`, `:placeholder-shown`, `:default`, `:indeterminate` | form-state styling | state classes |
| `::file-selector-button` | style file inputs natively | fake upload buttons |
| `mix-blend-mode` / `background-blend-mode` / `isolation: isolate` | duotone images, knockout text | Photoshopped assets |
| `offset-path` (motion path, widely Mar 2025) | `offset-path: circle(60%); animation: move …` animating `offset-distance` | JS path animation |
| `filter: drop-shadow()` | contour-following shadows on PNG/SVG/clip-path shapes | box-shadow on transparent images |

## Tier B — Baseline Newly Available

"Widely" = the date the row is due to move to Tier A.

| Feature | Since | Syntax reminder | Replaces |
|---|---|---|---|
| **Anchor positioning** (+ `anchor-size()`) | Core interoperable Jan 2026 (Firefox 147); full feature Baseline Dec 2026 | `anchor-name: --a; position-anchor: --a; position-area: block-end; position-try-fallbacks: flip-block`; `inline-size: anchor-size(inline)` | Popper/Floating UI |
| **View transitions (same-document)** | Baseline Oct 2025 | `document.startViewTransition()`, `view-transition-name` (incl. `match-element` for auto-naming lists), `view-transition-class` | FLIP libraries |
| **View transitions (cross-document)** | Baseline Dec 2026 (Firefox 162) | `@view-transition { navigation: auto; }` | SPA routers used only for page transitions |
| **Scroll-driven animations** (+ `timeline-scope`) | Baseline Oct 2026 (Firefox 159) | `animation-timeline: scroll()/view(); animation-range: entry 0% cover 40%` — keep content visible without it | scroll listeners, IntersectionObserver reveals |
| **`@scope`** | Baseline Mar 2026 | `@scope (.card) to (.slot) { … }` | CSS Modules-ish isolation |
| **`@property`** | Baseline Jul 2024 → Widely Jan 2027 | `@property --x { syntax: "<angle>"; … }` | JS variable tweening |
| **Relative color syntax** | Baseline Sep 2024 → Widely Mar 2027 | `oklch(from var(--brand) calc(l - .1) c h)` | Sass color fns |
| **`alpha()`** | Baseline Sep 2026 | `alpha(from var(--brand) / 50%)` — change only the alpha of any color | `color-mix(…, transparent)` tricks |
| **`light-dark()` with images** | Baseline Sep 2026 | `background-image: light-dark(url(l.png), url(d.png))` | duplicated dark-mode image rules |
| **`contrast-color()`** | Baseline Apr 2026 | `color: contrast-color(var(--bg))` | JS contrast computation |
| **`@starting-style`** | Baseline Aug 2024 → Widely Feb 2027 | entry states for first render / un-display-none | double-rAF hacks |
| **`transition-behavior: allow-discrete`** | Baseline Aug 2024 → Widely Feb 2027 | `transition: display .3s allow-discrete`. **Exit animations are Chromium-only polish today:** Firefox does not transition `display`, Safari 27 disabled `display` transitions on popovers/dialogs, and `overlay` is Chromium-only. Entry via `@starting-style` works everywhere | exit-animation JS |
| **Popover API** | Baseline Jan 2025 → Widely Jul 2027 | `popover`, `popovertarget` (implicit anchor), `:popover-open` | tooltip/menu managers |
| **`popover="hint"`** | Baseline Dec 2026 (Safari 27.3) | non-stacking ephemeral popovers (tooltips) — falls back to manual behaviour | tooltip managers |
| **Invoker commands** | Baseline Dec 2025 | `<button commandfor="d" command="show-modal">` | click handlers that only open/close |
| **`<dialog closedby>`** | Baseline Dec 2026 (Safari 27.3) | `<dialog closedby="any">` light dismiss (Esc still works without it) | backdrop click handlers |
| **`:open`** | Baseline May 2026 | open `<details>`/`<dialog>`/`<select>` | `[open]` attr selectors (still fine) |
| **`::details-content`** | Baseline Sep 2025 | animate disclosure content | accordion JS |
| `<details name>` exclusive accordions | Baseline Sep 2024 → Widely Mar 2027 | `name="faq"` | JS exclusivity |
| **`field-sizing: content`** | Baseline Jun 2026 | auto-growing textarea/input/select | autosize scripts |
| **`shape()`** | Baseline Feb 2026 | `clip-path: shape(from …, curve to …)` — responsive, calc-friendly | static `path()`/SVG |
| **Container style queries** | Baseline May 2026 | `@container style(--variant: featured)` (range syntax is Chromium-only) | variant prop classes |
| **`sibling-index()` / `sibling-count()`** | Baseline Aug 2026 (Firefox 154) | `animation-delay: calc(sibling-index() * 80ms)` | per-`:nth-child` delays |
| **`text-box` / `text-box-trim`** | Baseline Aug 2026 (Firefox 154) | `text-box: trim-both cap alphabetic` — optical vertical centering | line-height/padding fudging |
| **Typed `attr()`** | Baseline Dec 2026 (Safari 27.3) | `background: attr(data-c type(<color>), gray)` | inline-style/CSS-in-JS data bridges |
| **`random()`** | Baseline Dec 2026 (Safari 27.3) | `rotate: random(element-scoped, -4deg, 4deg)`; `random(0, 100, 10)` with a step | JS-randomized inline styles |
| **`progress()`** | Baseline Sep 2026 | `progress(100vw, 320px, 1200px)` → 0–1 ratio for fluid interpolation | hand-derived `clamp()` slopes |
| **`abs()` / `sign()`** | Baseline Jun 2025 | direction-aware math | `max(x, -1 * x)` trick |
| **`revert-rule`** | Baseline Sep 2026 | roll a declaration back to the previous matching rule | duplicated override rules |
| **`@supports at-rule()`** | Baseline Dec 2026 (Safari 27.3) | `@supports at-rule(@function) { … }` | no way to detect at-rules |
| **Media pseudo-classes** | Baseline Nov 2026 (Chrome 158) | `:playing`, `:paused`, `:muted`, `:buffering` | JS player-state classes |
| **Custom highlights** | Baseline Mar 2026 | `CSS.highlights.set("hit", new Highlight(range))` + `::highlight(hit)` | wrapping matches in spans |
| **`content-visibility`** | Baseline Sep 2025 | `content-visibility: auto` + `contain-intrinsic-size: auto 500px` — pure perf win, no guard | virtualization (some cases) |
| `backdrop-filter` (unprefixed) | Baseline Sep 2024 → Widely Mar 2027 | `blur(8px)` glass; add `-webkit-backdrop-filter` for Safari < 18 | duplicated blurred images |
| `scrollbar-gutter` / `scrollbar-width` | Baseline Dec 2024 → Widely Jun 2027 | `scrollbar-gutter: stable` prevents layout shift | width-calc hacks |
| `scrollbar-color` | Baseline Dec 2025 | themed scrollbars | `::-webkit-scrollbar` hacks |
| **`font-size-adjust`** | Baseline Jul 2024 → Widely Jan 2027 | `font-size-adjust: ex-height 0.53` — fallback fonts match x-height, less CLS | FOUT jank |
| Font metric overrides | Baseline Dec 2026 (Safari 27.3) | `@font-face { ascent-override: 90%; descent-override: 22%; line-gap-override: 0% }` (`size-adjust` is already widely available) | fallback-font layout shift |
| `::marker` (full styling) | Baseline Dec 2026 (Safari 27.3) | `color` and `font-size` work everywhere; other properties are ignored in Safari < 27.3 | list-style images |
| `user-select` (unprefixed) | Baseline Dec 2026 (Safari 27.3) | pair with `-webkit-user-select` for Safari < 27.3 | — |
| `::target-text` | Baseline Dec 2024 → Widely Jun 2027 | highlight scroll-to-text fragments | JS highlight |
| `text-decoration-skip-ink: all` | Baseline May 2026 | descender-aware underlines | — |
| `background-clip: border-area` | Baseline Dec 2026 (Firefox 162) | `background: linear-gradient(…) border-area; border: 2px solid transparent` — gradient borders | `border-image`, double-background hacks |
| `hyphenate-limit-chars` | Baseline Dec 2026 (Safari 27.3) | `hyphenate-limit-chars: 8 3 3` — stop ugly short hyphenations | — |
| Print: `@page`, `print-color-adjust` | Baseline Dec 2024 / May 2025 | page size/margins, keep backgrounds in print | print-view pages |

## Tier C — Limited availability (working fallback mandatory)

Guard with `@supports` whenever absence would change layout or function.
Rows marked *no guard needed* are pure polish that unsupporting browsers
simply ignore.

| Feature | Engines (Dec 2026) | Syntax reminder | Fallback |
|---|---|---|---|
| **Customizable `<select>`** | Chrome 135+, Safari 27+; no Firefox | `appearance: base-select` on `select` and `::picker(select)`; `::checkmark`, `<selectedcontent>` | native select |
| **`text-wrap: pretty`** | Chrome 117+, Safari 26+; no Firefox | body-text orphan/rag control | *no guard needed* — default wrapping |
| **CSS carousels** | Chromium 135+ | `::scroll-button(inline-end)`, `::scroll-marker`, `::scroll-marker-group` | scroll snap + small JS buttons |
| **`scroll-state()` queries** | Chromium 133+ (`scrolled` 144+) | `container-type: scroll-state;` `@container scroll-state(stuck: top)` | static styling / IO if essential |
| **`scroll-target-group` + `:target-current`** | Chromium 140+ | scroll-spy nav highlighting | IO-based scroll-spy if essential |
| **`if()`** | Chrome 137+, Safari 27.3+; no Firefox | `color: if(style(--dark: 1): white; else: black)` | duplicated rules |
| **`@function`** | Chrome 139+, Safari 27.3+; no Firefox | `@function --alpha(--c <color>, --a) returns <color> { result: … }` | custom properties |
| **`display: grid-lanes`** (masonry — CSSWG-settled name; old `grid-template-rows: masonry` lost) | Safari 26.4+ only (`fit-tolerance` 27.2+); Firefox preview; no Chromium | `display: grid-lanes; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr))` | grid or `columns` |
| **`interpolate-size` / `calc-size()`** | Chromium 129+; Safari preview | `:root { interpolate-size: allow-keywords }` → animate to `auto` | *no guard needed* — instant open; or grid `0fr→1fr` trick |
| **`corner-shape`** | Chromium 139+, Safari 27.3+; Firefox preview | `corner-shape: squircle` (needs border-radius) | border-radius |
| **`stretch` sizing keyword** | Chromium 138+, Safari 27+; no Firefox | `height: stretch` | `100%` / flex |
| **`margin-trim`** | Safari 16.4+, Chrome 155+; Firefox preview | container strips children's outer margins | `> :first-child { margin-block-start: 0 }` |
| **`reading-flow` / `reading-order`** | Chrome 137+ | `reading-flow: flex-visual` | avoid reordering interactive content |
| **Interest invokers** | Chromium 142+ | `interestfor` + `interest-delay` | popover + JS hover |
| **`::search-text`** | Chromium 144+ | style find-in-page matches | UA default highlight |
| **Anchored container queries** | Chromium 143+ | `@container anchored(fallback: flip-block)` | static arrow |
| **Scroll snap events** | Chromium 129+ | `scrollsnapchange`/`scrollsnapchanging` | scroll+IO |
| **Nested view-transition groups** | Chromium 140+ | `view-transition-group: nearest` | flat transitions |
| **Element-scoped view transitions** | Chromium 147+ | `element.startViewTransition()` — transitions inside one subtree | document-level transition |
| **Scroll-triggered animations** | Chromium 146+ | `animation-trigger` / `timeline-trigger` — run-once at a scroll threshold | scroll-driven / IO |
| **Gap decorations** | Chromium 149+ | `column-rule` / `row-rule` in grid and flex — styled gutters | borders or pseudo-element lines |
| **`border-shape`** | Chromium 147+ | non-rectangular borders from a `shape()` | `clip-path` + drop-shadow |
| **`accent-color`** | All engines, but not Baseline: Chrome Android and Safari < 26.2 don't guarantee legible contrast on the control | `accent-color: var(--brand)` | *no guard needed* — pick an accent that contrasts with both white and black marks |
| **`overlay`** | Chromium 117+ | `transition: overlay .25s allow-discrete` keeps top-layer during exit | *no guard needed* — instant exit |
| **`overflow-clip-margin`** | Firefox 148+ only (per Baseline data) | let clipped content bleed a set distance | extra wrapper padding |

### Tier C additions

| Feature | Engines (Dec 2026) | Syntax reminder | Fallback |
|---|---|---|---|
| **`initial-letter`** | Chromium 110+; Safari prefixed only (`-webkit-initial-letter`); no Firefox | `p::first-letter { initial-letter: 3; }` drop caps | float + font-size |
| **`hanging-punctuation`** | Safari only | `hanging-punctuation: first last` | — |
| **`text-spacing-trim`**, `word-break: auto-phrase` | Chromium | CJK punctuation/phrase-aware breaking | default breaking |
| **`color-mix()` with 3+ colors** | Firefox 150+, Safari 27+; no Chromium | `color-mix(in oklch, red, gold, blue)` | nested two-color `color-mix()` |
| **`prefers-reduced-transparency`** | Chromium 118+ only | reduce glass effects when asked | opaque default |
| **`inverted-colors`** | Safari only | undo double inversion on media | — |
| **`:has-slotted`** | Firefox 136+ only | style a slot by whether it has assigned content | default slot content |
| **`object-view-box`** | Chromium 104+, Safari 27.3+; no Firefox | crop/zoom `<img>` like SVG viewBox | wrapper + object-position |
| **`:heading` / `:heading()`** | Firefox 162+ (`:heading` also Safari 27+); no Chromium | `:heading(2, 3)` — select headings by level | `:is(h2, h3)` |
| **`random-item()`** | Safari 27.3+ only | pick one value from a list at random | `random()` + math |

## Watchlist — spec'd or experimental, not yet usable (re-check each update)

- **Native `@mixin` / `@apply`** — behind a flag in Chrome 141+; no stable engine.
- **Unprefixed `line-clamp`** — preview builds only; keep the `-webkit-box` pattern.
- **`text-fit`, `flex-wrap: balance`** — shipped in Chromium 150 only; too new to recommend. Fit-to-width headlines and balanced flex rows without JS.
- **`focusgroup`** — Chromium 150 only; declarative arrow-key navigation for toolbars/menus (replaces roving-tabindex JS).
- **`device-posture` / viewport segments** — Chromium only; foldable/dual-screen adaptation.
- **`scroll-snap-type: pair`, `scroll-axis-lock`** — Chromium 153–156 only.
- **`item-flow`** — CSSWG work unifying grid/flex/grid-lanes flow controls.
- **Interop 2027** — scope is due early February 2027; refresh the note under Known traps when it lands.

## Known traps

- **`color-contrast()` does not exist in shipping browsers** — some articles
  claim wide support; that's wrong. Use `contrast-color()` (Tier B).
- **Masonry syntax history:** `grid-template-rows: masonry` (old
  Firefox/Safari) and `display: masonry` were both superseded by
  `display: grid-lanes`. Don't emit the dead syntaxes.
- **`:valid`/`:invalid` fire before user interaction** — use
  `:user-valid`/`:user-invalid` for UX.
- **"Baseline" for a big feature can lag its usable core.** Anchor
  positioning worked in all engines from January 2026, but the feature's
  Baseline date is December 2026 because two late `position-visibility`
  values gate it. Read the per-engine versions, not just the badge.
- **A Baseline feature can still have a non-Baseline sub-feature.**
  `transition-behavior` is Baseline; transitioning `display` is not
  (see the Tier B row). Check the specific value you rely on.
- The W3C CSS Snapshot ranks by *spec maturity*, not browser adoption —
  `:has()`, nesting, and color-mix sit in "rough interop" tiers there while
  being fully production-safe. Trust Baseline for author decisions; use the
  Snapshot's §4 "safe to ship pre-CR" list as a secondary signal.
- Interop 2026 CSS focus areas (features that got safer this year): anchor
  positioning, zoom, container style queries, typed attr(), contrast-color(),
  custom highlights, dialogs/popovers, media pseudo-classes, scroll-driven
  animations, scroll snap, shape(), view transitions. Most have since
  reached Baseline.
