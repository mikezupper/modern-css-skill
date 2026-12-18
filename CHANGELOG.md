# Changelog

Every update to this skill is recorded here, newest first. Each entry is
dated with the day the tiers were verified, and names the data it was
verified against, so anyone can see what moved and why.

**How to add an entry** (step 6 of the
[update procedure](README.md#update-procedure)): copy the template below to
the top of the list, fill in only the sections that apply, and commit it
together with the changes it describes.

```markdown
## YYYY-MM-DD — one-line summary

Verified against: <data source + version, browser versions covered>

### Highlights
The three to five changes a reader should know about.

### Promoted
Tier C → B (reached Baseline) and Tier B → A (reached Widely Available).

### Corrected
Rows that were wrong in the previous version, and what they say now.

### Added
Features and recipes that are new to the skill.

### Engine notes
Still the same tier, but the browser-support note changed.

### Docs and examples
Changes outside the matrix.

### Open items
Things left unresolved, and what is due before the next pass.
```

---

## 2026-12-18 — Ten features reach Baseline; first full re-verification

Verified against: [web-features](https://github.com/web-platform-dx/web-features)
3.51.0 and [browser-compat-data](https://github.com/mdn/browser-compat-data)
8.1.14, covering Chrome 159, Firefox 162, and Safari 27.3. Every row of
`references/feature-support.md` was checked against the dataset.

### Highlights

- **Scroll-driven animations are Baseline** (Firefox 159, Oct 27). The
  biggest "replace the scroll listener" feature moves from Tier C to B.
- **Cross-document view transitions are Baseline** (Firefox 162, Dec 8).
  One CSS rule for MPA page transitions, now in every engine.
- **`light-dark()` and `text-wrap: balance` are Widely Available** (Nov 13)
  and move to Tier A — the theming architecture is now fully unguarded.
- **Safari 27.3 (Dec 14) closed a batch of gaps:** `<dialog closedby>`,
  `popover="hint"`, typed `attr()`, `random()`, and `@supports at-rule()`
  all became Baseline on the same day.
- **Exit animations are Chromium-only for now.** Firefox does not transition
  `display`, and Safari 27 disabled `display` transitions on popovers and
  dialogs. Entry animations are unaffected.

### Promoted

Tier C → Tier B (Baseline Newly Available):

| Feature | Baseline since | Last engine to ship |
|---|---|---|
| `sibling-index()` / `sibling-count()` | 2026-08-18 | Firefox 154 |
| `text-box` / `text-box-trim` | 2026-08-18 | Firefox 154 |
| Scroll-driven animations (incl. `timeline-scope`) | 2026-10-27 | Firefox 159 |
| Media pseudo-classes (`:playing`, `:paused`, `:muted`…) | 2026-11-19 | Chrome 158 |
| Cross-document view transitions | 2026-12-08 | Firefox 162 |
| `<dialog closedby>` | 2026-12-14 | Safari 27.3 |
| `popover="hint"` | 2026-12-14 | Safari 27.3 |
| Typed `attr()` | 2026-12-14 | Safari 27.3 |
| `random()` (from the Watchlist) | 2026-12-14 | Safari 27.3 |
| `@supports at-rule()` | 2026-12-14 | Safari 27.3 |

Tier B → Tier A (Baseline Widely Available):

| Feature | Widely available since |
|---|---|
| `light-dark()` | 2026-11-13 |
| `text-wrap: balance` | 2026-11-13 |

Also now genuinely Widely Available (already listed in Tier A): `zoom`
(Nov 14), `:state()` (Nov 17), `round()`/`mod()`/`rem()` (Nov 17), gradient
interpolation such as `linear-gradient(in oklch, …)` (Dec 11).

### Corrected

These rows were mis-tiered in the 2026-07-22 release.

| Feature | Was | Now | Why |
|---|---|---|---|
| `text-wrap: pretty` | B | C (unguarded polish) | Firefox has never shipped it |
| Invoker commands (`commandfor`/`command`) | C | B | Baseline since Dec 2025 |
| Custom highlights (`::highlight()`) | C | B | Baseline since Mar 2026 |
| `abs()` / `sign()` | C | B | Baseline since Jun 2025 (Chrome 138) |
| `anchor-size()`, `view-transition-name: match-element` | C | B | Ship as part of their Baseline parent features |
| `image-rendering` | B | A | Widely available since 2024 |
| `content-visibility` | A | B | Baseline only since Sep 2025 |
| `backdrop-filter` (unprefixed) | A | B | Baseline Sep 2024; widely Mar 2027 |
| `scrollbar-gutter`, `scrollbar-width`, `scrollbar-color` | A | B | Baseline Dec 2024 / Dec 2025 |
| `font-size-adjust` | A | B | Baseline Jul 2024; widely Jan 2027 |
| `::target-text` | A | B | Baseline Dec 2024 |
| `@page`, `print-color-adjust` | A | B | Baseline Dec 2024 / May 2025 |
| `::marker` (full styling), unprefixed `user-select` | A | B | Complete in Safari only since 27.3 |
| `accent-color` | A | C (unguarded polish) | Not Baseline: contrast not guaranteed on Chrome Android and Safari < 26.2 |
| `:has-slotted` | "newly 2025" | C | Firefox only |

Other fixes:

- `@scope` Baseline date is March 2026 (Safari 26.4), not December 2025.
- Anchor positioning: core interoperable since January 2026, but the
  feature's Baseline date is December 2026 (two late `position-visibility`
  values). Both dates are now shown.
- Container queries were Widely Available in August 2025, not February 2026.
- Unprefixed `line-clamp` is not in any stable engine (the file said
  Chromium).
- `initial-letter` is prefixed-only in Safari; `prefers-reduced-transparency`
  and scroll snap events are Chromium-only.
- `transition-behavior` row now states that `display` transitions (the exit
  half of dialog/popover animations) work only in Chromium.
- The Tier C policy now says explicitly that pure-polish declarations which
  are simply ignored (`text-wrap: pretty`, `interpolate-size`,
  `accent-color`) may be used without an `@supports` guard.

### Added

New Tier B rows: `alpha()`, `progress()`, `light-dark()` with image values,
`revert-rule`, `background-clip: border-area`, font metric overrides
(`ascent-override` etc.), `hyphenate-limit-chars`.

New Tier A rows: `align-content` in block layout (vertical centering without
flex/grid), `linear()` easing.

New Tier C rows: element-scoped view transitions, gap decorations (from the
Watchlist), `border-shape`, `::search-text`, `overlay`,
`overflow-clip-margin`, `color-mix()` with three or more colors,
`:heading`/`:heading()`, `random-item()`.

New Watchlist items: `text-fit`, `flex-wrap: balance`, `focusgroup`,
`scroll-snap-type: pair`, `scroll-axis-lock`.

Elsewhere:

- `SKILL.md` hack-replacement table: three new rows (`random()`,
  `background-clip: border-area`, `align-content: center`), and every row
  now has a tier.
- `references/recipes.md`: recipe 21, "Newly Baseline polish" (gradient
  borders, `alpha()`, `random()`, block centering).
- Two new "Known traps" about Baseline dates lagging a usable core, and
  Baseline features with non-Baseline sub-features.

### Engine notes

Still Tier C, support note updated:

- Customizable `<select>`: Safari 27 stable (was "27β"); still no Firefox.
- `if()`, `@function`, `corner-shape`, `object-view-box`: Safari 27.3 joins
  Chrome.
- `stretch`: Safari 27 joins Chrome.
- `margin-trim`: Chrome 155 joins Safari — no longer Safari-only.
- `display: grid-lanes`: ships in Safari 26.4+ (was "no stable engine").
- Interest invokers and scroll-triggered animations: shipped in stable
  Chromium (were "experimental").
- `:heading()`: shipped in Firefox 162, not Chromium.
- Native `@mixin`: behind a flag in Chrome 141+.

### Docs and examples

- `README.md`: this changelog is now step 6 of the update procedure; the
  web-features dataset is documented as the mechanical verification source;
  CSS Wrapped link points at the 2026 edition; the Overview tree lists
  `examples/`, `CHANGELOG.md`, and `LICENSE`; badge, footer, and "next due"
  dates bumped.
- `examples/`: tier labels in comments and on-page badges updated in all
  four demos. No behaviour changed — every existing `@supports` guard and
  fallback stays in place.
- All 21 external reference links were checked and resolve.

### Open items

- **Interop 2027** scope is due early February 2027 — refresh the Interop
  note in "Known traps" then.
- **Due to reach Widely Available (Tier B → A) before the next pass:**
  `@property` (Jan 9, 2027), `font-size-adjust` (Jan 25), `@starting-style`
  and `transition-behavior` (Feb 6), `<details name>` (Mar 3), relative
  color syntax and `backdrop-filter` (Mar 16), `scrollbar-gutter`/
  `scrollbar-width` and `::target-text` (Jun 11).
- **Watch:** whether Safari re-enables `display` transitions on
  dialogs/popovers and whether Firefox ships them — that decides when exit
  animations become cross-browser.
- `overscroll-behavior` and `background-clip: text` stay in Tier A although
  the Baseline dataset flags them: both work in every engine for the uses
  this skill recommends, and the flags come from edge-case bugs now
  described in their rows.
- Next full re-verification: June 2027.

## 2026-07-23 — License change

- Switched the license from MIT to CC BY 4.0.

## 2026-07-22 — Initial release

- `SKILL.md`: philosophy, three-tier feature policy, JS-hack replacement
  table, layout / motion / component / performance / accessibility / craft
  playbooks.
- `references/feature-support.md`: dated Baseline support matrix.
- `references/recipes.md`: 20 copy-paste patterns.
- `examples/`: four self-contained showcase pages.
