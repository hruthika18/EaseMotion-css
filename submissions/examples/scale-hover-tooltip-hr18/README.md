# Slide-Up Drawer for SaaS Showcase Layouts

A pure CSS/HTML bottom-sheet drawer that glides up from off-screen with a
smooth deceleration curve. Built for SaaS showcase layouts — pricing
comparisons, feature breakdowns, upgrade prompts, changelogs.

No JavaScript is required. Open/close state is driven entirely by the
**checkbox + `:checked` + general-sibling-selector** pattern: a visually
hidden `<input type="checkbox">` holds the state, and any `<label for="...">`
(the trigger button, the backdrop, the close icon) toggles it.

## Files

- `demo.html` — standalone showcase page: a SaaS landing hero with a
  "Compare Plans" trigger that opens a 3-tier pricing drawer
- `style.css` — the component styles
- `README.md` — this file

## Usage

```html
<link rel="stylesheet" href="style.css" />

<!-- 1. The state-driving checkbox — place once, anywhere before the labels/drawer -->
<input type="checkbox" id="sd-toggle" class="sd-toggle" aria-hidden="true" />

<!-- 2. Any trigger is just a label pointing at the checkbox -->
<label for="sd-toggle" class="sd-trigger">Compare Plans</label>

<!-- 3. Backdrop — also a label, so clicking it closes the drawer -->
<label for="sd-toggle" class="sd-backdrop" aria-hidden="true"></label>

<!-- 4. The drawer itself -->
<aside class="sd-drawer" role="dialog" aria-modal="true" aria-labelledby="sd-drawer-title">
  <div class="sd-drawer__handle" aria-hidden="true"></div>
  <label for="sd-toggle" class="sd-drawer__close" aria-label="Close" tabindex="0">✕</label>
  <h2 id="sd-drawer-title">Compare plans</h2>
  <!-- drawer content -->
</aside>
```

**Important:** the checkbox, backdrop, and drawer must all be **siblings at
the same DOM level** (the CSS relies on `~`, the general sibling
combinator) — don't nest the backdrop/drawer inside the page content.

## CSS Custom Properties

| Property | Default | Description |
|---|---|---|
| `--sd-accent` | `#4f46e5` | Primary accent color (trigger button, highlighted plan, focus ring) |
| `--sd-accent-hover` | `#4338ca` | Accent color on trigger hover |
| `--sd-accent-soft` | `#eef2ff` | Soft accent tint for the highlighted plan card |
| `--sd-drawer-duration` | `420ms` | Duration of the slide-up transition |
| `--sd-drawer-ease` | `cubic-bezier(0.16, 1, 0.3, 1)` | Smooth-deceleration easing for the drawer |
| `--sd-backdrop-duration` | `320ms` | Duration of the backdrop fade |
| `--sd-bg` / `--sd-surface` / `--sd-border` | — | Page background, card surface, and border colors |
| `--sd-text` / `--sd-text-muted` | — | Primary and secondary text colors |
| `--sd-success` / `--sd-success-soft` | — | Checkmark and success accent colors |

## Features

- **Pure CSS state management**: no JavaScript, no `<dialog>` polyfills —
  the checkbox hack drives open/closed state, and works with any number of
  triggers pointing at the same `id`.
- **Smooth slide-up motion**: the drawer transitions `transform: translateY()`
  (not `top`/`bottom`) so it stays on the GPU-accelerated compositing path
  for a jank-free animation even on lower-powered devices.
- **Backdrop + click-outside-to-close**: the backdrop is itself a label, so
  clicking anywhere outside the drawer closes it — no extra markup or
  scripting needed.
- **Keyboard operable**: the trigger and close control are focusable labels
  (`tabindex="0"` on the close icon), and the checkbox itself is
  tab-reachable, so the drawer can be opened and closed with Space/Enter.
- **Scroll lock**: while open, the checkbox's `:checked` state also
  constrains the page's scroll via a sibling selector, preventing background
  scroll-through on mobile.
- **Fully responsive**: the drawer's max-width, max-height, and padding
  scale down for tablet and mobile, and the pricing grid collapses to a
  single column under 560px.
- **Accessible by default**: uses `role="dialog"`, `aria-modal="true"`, and
  `aria-labelledby` pointing at the drawer heading, and honors
  `prefers-reduced-motion` by collapsing all transitions to near-instant.

## Known limitation

Because this is pure CSS with no JavaScript, the drawer **cannot close on
the Escape key** — CSS has no way to listen for keyboard events beyond
`:focus`/`:checked`. Closing is available via the backdrop click, the close
icon, or toggling the trigger again. If Escape-to-close is a hard
requirement for a given project, a few lines of JavaScript (listening for
`keydown` and un-checking the input) can be layered on top without changing
any of the CSS here.

## Browser support

Uses `backdrop-filter` for the backdrop blur (supported in all current
evergreen browsers — Chrome/Edge 76+, Firefox 103+, Safari 9+). On browsers
without `backdrop-filter` support, the backdrop still darkens correctly; it
just won't blur the content behind it.
