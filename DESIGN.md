# DESIGN.md: Night Out

How night-out.joekarlsson.com looks, written for agents. Every value below is read from the code and names its file. This repo has no `DECISIONS.md` yet; if one is added, it outranks this file.

## 1. Overview

A night-sky phone app: deep purple-black, one hot pink for the plan and the votes, and a yellow moon for focus and status. The logo is a yellow crescent moon behind four pink vote bars (`public/favicon.svg`). The page is a map beside a list: pick bars, share the link, tap to vote, watch the bars fill.

It is not a nightlife-marketing page with photos and gradients, and not a light theme: the site is dark only (`color-scheme: only dark` in `src/style.css`, plus the `color-scheme` and `darkreader-lock` metas in `index.html`). There are no shadows, no gradients and no web fonts.

## 2. Colors

Tokens in `:root`, `src/style.css`:

| Name | Hex | Role |
|---|---|---|
| `--bg` | `#14111c` | Page background, map control background, map attribution, vote bar track, dot outline, browser `theme-color` (`index.html`) |
| `--surface` | `#221d2e` | Place rows, vote buttons, demo banner, crowd feed rows, map placeholder, footer, share input |
| `--text` | `#f4f1f8` | Body text, button text, hover fill |
| `--muted` | `#c9c3d6` | Lede, meta lines, vote counts, footer text, disabled buttons, unselected map dots, share input border |
| `--pink` | `#ff2e88` | Primary button fill, button borders, checkbox accent, selected map dot, voted button border, vote bar fill, new-vote flash |
| `--pink-text` | `#ff6aa9` | Links (a lighter pink that reads as text on `--bg`) |
| `--moon` | `#f6e86b` | Focus ring, skip link, status lines, the "You" map dot |
| `--on-pink` | `#14111c` | Text on a pink fill |

The live map uses OpenFreeMap's `fiord` style (`src/map-style.js`), a dark blue vector style; the demo shows pre-rendered images of the same style (`public/demo-map-*.webp`). MapLibre's zoom icons are inverted to white on `--bg` (`style.css`).

Accent rationing: pink means "the plan and the votes" (the one primary action, selected bars, your vote, vote share). Yellow means "look here" (focus, status, you on the map). Everything else is the purple-black neutrals.

## 3. Typography

No web fonts: the system stack `system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif` (`--font`, `style.css`).

Scale tokens: `--step-0 1rem`, `--step-1 1.25rem`, `--step-2 clamp(1.75rem, 1.2rem + 2.4vw, 2.75rem)`.

| Role | Font | Size | Weight | Line height | Where used |
|---|---|---|---|---|---|
| Page title `h1` | System | `clamp(1.75rem, 1.2rem + 2.4vw, 2.75rem)` | browser bold | 1.15 | "Where are we going tonight?" |
| Section heading `h2` | System | 1.25rem | browser bold | 1.15 | "Tap a bar to vote", "Friends voting" |
| Legend | System | 1.25rem | 700 | 1.5 | "Choose two or more bars for the vote" |
| Brand | System | 1.25rem | 700 | 1.5 | Header logo text, beside a 40×40 logo |
| Lede | System, `--muted` | 1.25rem | 400 | 1.5 | Intro line under the title, max 60ch |
| Body | System | 1rem | 400 | 1.5 | `body` |
| Buttons | System | 1rem | 600 | 1.5 | `.button` |
| Place name | System | 1rem | 600 | 1.5 | Pick list and vote buttons |
| Place meta | System, `--muted` | 0.9375rem | 400 | 1.5 | Distance and type under a place name |
| Map credit | System | 0.75rem | 400 | 1.4 | MapLibre attribution and the static map credit |

Prose is capped at 70ch (`.status`, `.share`, `.about p`, `.site-footer p`).

## 4. Layout

Spacing scale (`style.css`): `--space-1 .25rem`, `--space-2 .5rem`, `--space-3 1rem`, `--space-4 1.5rem`, `--space-5 2rem`, `--space-6 3rem`, `--space-7 4rem`.

- **Column:** header, main and footer share padding `--column: max(var(--gutter), calc((100% - 1440px) / 2))`, so content is at most 1440 px wide and centered (`style.css`).
- **Map and list (`.layout`):** map first, then the list; side by side on wide screens (see Responsive behavior).
- **Pick list:** rows 56 px min height; the "Start the vote" button sticks to the bottom of the screen, full width, above the safe-area inset (`.sticky-action`).
- **Demo map:** a pre-rendered image centered at its own size so the dots line up (`.static-map`, `src/static-map.js`).

## 5. Responsive behavior

Mobile first: three `min-width`/`max-width` media queries in `src/style.css`, no container queries, no JS width checks. The header is the brand alone, so there is no nav to collapse.

- **Breakpoints:**
  - **599 px and under** (`style.css:297`): the demo map image drops from 900×720 to 600×520. The image is wider than a phone either way; `.static-map` clips it (`overflow: hidden`) around its center, so the edges are cropped, never scrolled.
  - **700 px** (`style.css:28`): the side gutter grows from 1rem to 2rem.
  - **900 px** (`style.css:216`): `.layout` goes from one column to two, `minmax(0, 3fr)` map beside `minmax(320px, 2fr)` list; the map turns sticky at `min(70svh, 720px)` tall. Under 900 px the map sits above the list at 50svh, clamped to 280-520 px (`style.css:230`).
- **Phone (390 px) and 320 px:** checked headless on the home page (demo running), the demo's vote page (`?fast`) and About (2026-12-08): nothing scrolls sideways. Buttons and the share input fill the width and wrap (`.actions` is a wrapping flex row); "Start the vote" stays pinned to the bottom above the safe-area inset. `e2e/app.spec.js` checks 320 and 390 px for sideways scroll on every run.
- **Wide (2560 px):** content stops at 1440 px (`--page-max`, `style.css:23`) and centers on `--bg`; the footer's `--surface` band runs the full width (`style.css:501`). `e2e/app.spec.js` checks the pick view stays in the centered column at 2560 px.
- **Touch:** no `(hover: hover)` or `(pointer: coarse)` rules. Tap targets: `.button` 48 px (`style.css:150`), pick rows and vote buttons 56 px (`:357`, `:424`), share input 48 px (`:410`), brand 44 px (`:122`). The pick checkboxes are 24 px, but the whole 56 px row is their label, so the row is the target. Footer and attribution links are inline text, 15-18 px tall. The live map uses MapLibre's `cooperativeGestures` (two fingers to pan on a phone, so one finger scrolls the page) with rotation off (`src/map.js:43`, `:49`).

## 6. Shapes and depth

- **Radius:** `--radius: 0.5rem` on buttons, rows, banner, map, inputs and feed items; vote bars `1rem` (a pill); map dots round.
- **Borders:** 2 px on buttons (pink), the share input (`--muted`), vote buttons (transparent until voted or hovered), and map dots (`--bg`, so they lift off the map).
- **Shadows:** none, except the inset pink edge that flashes on a new crowd vote (`crowd-arrive`).
- **Depth:** surfaces step from `--bg` to `--surface`; no overlays or modals.

## 7. Components

### Buttons

| Variant | Rest | Hover | Pressed | Keyboard focus | Disabled |
|---|---|---|---|---|---|
| `.button` (secondary) | Transparent, 2 px `--pink` border, `--text`, 600, 48 px min height, 0.5rem radius | `--text` fill and border, `--bg` text | not styled (`:active`) | 3 px `--moon` outline, 2 px offset | Transparent, `--muted` border and text, not-allowed cursor |
| `.button.primary` | `--pink` fill, `--on-pink` text | Same white swap | not styled | Same ring | Same as secondary disabled ("Start the vote" until two bars are picked; "Find bars near me" while searching) |
| `.vote-button` | `--surface` row, name left, count right in `--muted`, vote bar underneath, 2 px transparent border, 56 px min height | Border `--text`; your vote keeps its pink border | Your vote (`aria-pressed="true"`): 2 px `--pink` border, also under the pointer; count says ", yours" | Same ring | not styled |

### Links

| Variant | Rest | Hover | Pressed | Keyboard focus | Disabled |
|---|---|---|---|---|---|
| Inline link | `--pink-text`, underlined (0.15em offset) | `--text` | not styled | 3 px `--moon` ring | n/a |
| Brand | `--text`, 700, no underline, 44 px min height | `--text` (no change) | not styled | Ring | n/a |
| Skip link | Off screen | | | Drops in top left: `--moon` fill, `--bg` text | |
| Link styled as button (About and 404 pages, "Plan a night out") | `.button.primary`; `a.button` is `inline-flex` so the 48 px min height applies to a link too | Same as button | not styled | Ring | n/a |

### Inputs and lists

| Variant | Rest | Hover | Checked / selected | Focus | Disabled |
|---|---|---|---|---|---|
| Place row (pick list) | `--surface` label, 24 px checkbox with `accent-color: --pink`, name 600, meta `--muted` | not styled | Only the checkbox shows it; the bar's map dot grows to 20 px and turns pink | Ring on the checkbox | not styled |
| Share link input | `--surface`, 2 px `--muted` border, 48 px min height, read-only | not styled | n/a | Ring | n/a |

### Status and feedback

| Component | Look | Source |
|---|---|---|
| Demo banner | `--surface` box with the explanation and a primary "Start your own plan" button on the right | `.demo-banner`, `index.html` |
| Status line | `--moon` text, holds 1.5em so nothing jumps, announced (`role="status"`) | `.status` |
| Vote bar | 6 px pill on `--bg`, pink fill at the bar's share of the votes (`--share` set by `src/main.js`) | `.vote-bar` |
| Crowd feed | `--surface` rows; a new vote flashes a 6 px pink inset edge that fades over 1.2 s | `.crowd-feed`, `crowd-arrive` |
| Waiting | "Waiting for friends to vote…" in `--muted` | `.crowd-waiting` |
| Map failed (no WebGL) | The map box shows centered text on `--surface` | `.map.map-failed` |
| Broken link | Its own view with a lede explaining the link was cut off | `#broken-view` |

### Map

| Element | Look | Source |
|---|---|---|
| Bar dot | 16 px circle, `--muted`, 2 px `--bg` ring | `.map-dot` |
| Selected bar dot | 20 px, `--pink` | `.map-dot-bar.is-selected` |
| You | 20 px, `--moon` | `.map-dot-you` |
| Zoom buttons | 36×36 on `--bg`, icons inverted to white, top left, no compass | `style.css`, `src/map.js` |
| Attribution | `--bg` strip, 0.75rem `--text`, links `--pink-text` | `style.css` |

Dots are `aria-hidden`: the list next to the map is the accessible version (`src/map.js`).

## 8. Motion

| What | Duration | Easing | Source |
|---|---|---|---|
| New crowd vote | 1.2 s pink inset edge fading out | `ease-out` | `crowd-arrive` in `style.css`; only for votes under 2 s old (`src/main.js`) |
| Autoplay demo | One step every 900 ms (divided by the `?fast` speed): picks three bars, then opens the vote | n/a | `AUTOPLAY_STEP_MS` in `src/main.js` |
| Simulated friends | First vote after 1-2 s, last after 15-25 s | n/a | `src/crowd.js` |
| Map fit | Instant (`duration: 0`) | none | `src/map.js` |

Buttons and links change color instantly; there are no CSS transitions.

Reduced motion (`prefers-reduced-motion: reduce`): every transition and animation is off and scrolling is instant (`style.css`); the crowd-feed flash only runs under `no-preference`; the autoplay demo skips its timed steps and jumps straight to the finished demo vote (`startAutoplay` in `src/main.js`). The simulated friends still vote over time.

## 9. Do's and don'ts

There is no `DECISIONS.md`; these come from the code.

- **Do** keep pink for the plan and votes and yellow for focus, status and "you"; no third accent.
- **Do** keep the page in the autoplay demo's first state in the HTML, so nothing moves when the script runs (`index.html` comment).
- **Do** keep status lines holding their height (`min-height: 1.5em`) so messages don't shift the page.
- **Do** keep the map out of the accessibility tree and the list as the real control (`src/map.js`).
- **Don't** load MapLibre for the demo: it shows a pre-rendered map until the first interaction (`README.md`).
- **Don't** add web fonts, shadows, gradients or a light theme; none exist in `style.css`.
- **Don't** put simulated votes in the link; they're on screen only and say so (`index.html`, `README.md`).

## 10. Example prompts

1. "Add a 'Remove my vote' button under the vote list: a secondary `.button` (transparent, 2 px `#ff2e88` border, `#f4f1f8` text, 600 weight, 48 px tall, 0.5rem radius) that turns white with `#14111c` text on hover and gets the 3 px `#f6e86b` focus ring; disabled (muted border and text) when you haven't voted."
2. "Show each bar's opening hours in the pick list: a second meta line in `--muted` `#c9c3d6` at 0.9375rem under the place name, inside the existing 56 px `--surface` row; no new colors."
3. "Mark the leading bar on the vote page: add a 'Leading' word after its vote count in `--pink-text` `#ff6aa9` (no badge, no box); announce a change of leader in the `#vote-status` line (yellow `#f6e86b`, `role=status`, fixed 1.5em height) rather than a popup."

## 11. Known gaps

- No `DECISIONS.md`, so there are no dated verdicts; the do's and don'ts are the code's own patterns.
- Pressed (`:active`) states are not styled anywhere.
- A checked place row isn't highlighted beyond its checkbox (no `:has(:checked)` style); hover on place rows is not styled.
- Vote buttons have no disabled style.
- Footer and map attribution links are inline text, under the 44 px tap target.
- Headings use the browser's default bold; no weight is set in `style.css`.
- The fiord map style's own colors come from OpenFreeMap and aren't listed here.
