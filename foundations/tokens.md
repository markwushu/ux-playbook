# Design Tokens

The base design language for all products. These values are the source of truth. Platform implementations (CSS custom properties, Swift constants, Kotlin/Compose tokens) should derive from these — not define their own.

---

## Spacing

Based on an 8pt grid. All spacing values are multiples of 4px, with preference for multiples of 8px.

| Token       | Value | Use                                          |
|-------------|-------|----------------------------------------------|
| `space-1`   | 4px   | Micro gaps (icon-to-label, tight list items) |
| `space-2`   | 8px   | Inner padding for compact components         |
| `space-3`   | 12px  | Supplementary internal spacing               |
| `space-4`   | 16px  | Standard internal padding                    |
| `space-5`   | 20px  | Breathing room within sections               |
| `space-6`   | 24px  | Between related components                   |
| `space-8`   | 32px  | Section separators                           |
| `space-10`  | 40px  | Major layout gaps                            |
| `space-12`  | 48px  | Page-level spacing                           |
| `space-16`  | 64px  | Hero/section-level spacing                   |

**Rule:** Never hardcode spacing values in a component. Always reference a token.

---

## Typography Scale

A modular scale (ratio ≈ 1.25) applied consistently across products. Exact pixel values may shift per platform (iOS Dynamic Type, Android sp) but the scale relationships hold.

| Token          | Size  | Weight        | Use                              |
|----------------|-------|---------------|----------------------------------|
| `text-xs`      | 11px  | Regular / 400 | Captions, legal, metadata        |
| `text-sm`      | 13px  | Regular / 400 | Supporting text, labels          |
| `text-base`    | 15px  | Regular / 400 | Body copy (mobile)               |
| `text-md`      | 16px  | Regular / 400 | Body copy (web)                  |
| `text-lg`      | 18px  | Medium / 500  | Subheadings, card titles         |
| `text-xl`      | 22px  | Semibold / 600| Section headings                 |
| `text-2xl`     | 28px  | Bold / 700    | Page titles                      |
| `text-3xl`     | 36px  | Bold / 700    | Hero headings                    |
| `text-4xl`     | 48px+ | Bold / 700    | Display / marketing headings     |

**Line height:** Body text `1.5–1.6`. Headings `1.1–1.2`. Never less than `1.0` on any text.

**Minimum readable size:** `12px` on screen. `11px` only for truly supplementary content (timestamps, legal copy).

---

## Colour System

Semantic tokens only in components. Raw hex values belong only in the token definitions, never in component styles.

### Semantic categories

| Category    | Tokens                                      | Notes                                      |
|-------------|---------------------------------------------|--------------------------------------------|
| Brand       | `color-brand-primary`, `color-brand-accent` | Project-specific, defined per product      |
| Neutral      | `color-neutral-0` → `color-neutral-900`    | 0 = white, 900 = near-black                |
| Interactive | `color-interactive`, `color-interactive-hover`, `color-interactive-active` | For links, buttons, focus |
| Feedback    | `color-success`, `color-warning`, `color-error`, `color-info` | Status and system states |
| Surface     | `color-surface`, `color-surface-raised`, `color-surface-overlay` | Background layers |
| Text        | `color-text-primary`, `color-text-secondary`, `color-text-disabled`, `color-text-inverse` | |

### Rules
- Never use a feedback colour (success/error/warning) for anything outside its semantic role
- Colour must never be the *only* differentiator for state (always pair with icon, pattern, or label)
- All text colour pairings must meet WCAG AA at minimum (4.5:1 for body, 3:1 for large text)

**See also:** [`/foundations/accessibility.md`](./accessibility.md)

---

## Elevation / Shadow

| Token            | Use                                   |
|------------------|---------------------------------------|
| `elevation-0`    | Flat (no shadow)                      |
| `elevation-1`    | Cards, list items (subtle lift)       |
| `elevation-2`    | Dropdowns, popovers                   |
| `elevation-3`    | Modals, dialogs                       |
| `elevation-4`    | Toasts, snackbars (top layer)         |

**Rule:** Elevation should reflect logical hierarchy, not aesthetics. Don't use shadows decoratively.

---

## Border Radius

| Token         | Value | Use                              |
|---------------|-------|----------------------------------|
| `radius-sm`   | 4px   | Small elements (tags, badges)    |
| `radius-md`   | 8px   | Cards, inputs, buttons           |
| `radius-lg`   | 12px  | Modals, panels, large containers |
| `radius-xl`   | 16px  | Sheets, large cards              |
| `radius-full`  | 9999px | Pills, avatars, toggles        |

---

## Motion

| Token                  | Value    | Use                                    |
|------------------------|----------|----------------------------------------|
| `duration-instant`     | 0ms      | No animation (reduced motion, tests)   |
| `duration-fast`        | 100ms    | State changes (hover, active)          |
| `duration-base`        | 200ms    | Standard transitions                   |
| `duration-slow`        | 300ms    | Component entry/exit                   |
| `duration-deliberate`  | 500ms    | Page transitions, large reveals        |
| `easing-standard`      | `ease-in-out` | General purpose                   |
| `easing-enter`         | `ease-out`    | Elements entering the screen          |
| `easing-exit`          | `ease-in`     | Elements leaving the screen           |
| `easing-spring`        | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Playful spring effect |

**Rule:** Always respect `prefers-reduced-motion`. When set, durations collapse to `duration-instant`.

**See also:** [`/principles/interaction.md`](../principles/interaction.md)
