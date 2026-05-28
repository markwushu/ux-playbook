# Interaction Principles

How elements move, respond, and behave. These govern animation, transitions, and the feedback loop between user action and system response.

---

## Core principle

Motion communicates meaning. Every animation should do one of three things: orient the user (something arrived, something left), confirm an action (something happened), or reveal structure (here is how things relate). If it does none of these, remove it.

---

## Timing

Refer to duration tokens in [`/foundations/tokens.md`](../foundations/tokens.md).

| Duration          | Value  | When to use                                          |
|-------------------|--------|------------------------------------------------------|
| `instant`         | 0ms    | Reduced motion, state toggles that need no animation |
| `fast`            | 100ms  | Hover states, active/pressed states                  |
| `base`            | 200ms  | Standard component transitions                       |
| `slow`            | 300ms  | Entry and exit of components (modals, toasts, drawers) |
| `deliberate`      | 500ms  | Page-level transitions, large content reveals        |

**Rule:** Err on the side of faster. An animation that feels too fast can be slowed; one that feels too slow is annoying every single time.

---

## Easing

| Easing            | Curve                            | Use                                         |
|-------------------|----------------------------------|---------------------------------------------|
| `standard`        | `ease-in-out`                    | State changes with a defined start and end  |
| `enter`           | `ease-out`                       | Elements arriving (start fast, ease to rest)|
| `exit`            | `ease-in`                        | Elements leaving (start slow, exit quickly) |
| `spring`          | `cubic-bezier(0.34, 1.56, 0.64, 1)` | Playful interactions, pull-to-refresh    |

**Rule:** Enter and exit animations use different easings. An element entering decelerates (it arrives). An element leaving accelerates (it departs). Symmetrical easings for both feels mechanical.

---

## Entry and Exit

- Elements entering the screen: fade in + slight translate (12–16px upward, toward the viewer)
- Elements leaving the screen: fade out + slight translate (same direction as entry, but reversed)
- Modals: fade + scale from 0.96 → 1.0 (enter); reverse on exit
- Bottom sheets: slide up from bottom (enter); slide down (exit)
- Toasts: slide in from top/bottom edge; auto-dismiss with fade

---

## Staggered Animation

When multiple elements appear together (a list, a grid of cards), stagger their entry animations:

- Delay between items: 30–50ms
- Maximum total stagger: 300ms (if 10 items, cap at 300ms, not 10 × 50ms = 500ms)
- Stagger on initial load only — not on every re-render

---

## Micro-interactions

| Trigger            | Response                                                    |
|--------------------|-------------------------------------------------------------|
| Button press       | Scale down slightly (0.97) + colour darken, `duration-fast` |
| Toggle on          | Thumb slides across, colour transitions, `duration-base`    |
| Checkbox tick      | Draw-in animation on the checkmark                          |
| Like / favourite   | Scale up (1.2) briefly, colour fills, `duration-base`       |
| Destructive action | Red colour + shake animation on confirm                     |
| Success            | Brief scale + colour pulse, or checkmark draw-in            |
| Error              | Shake animation (horizontal), red state, `duration-fast`    |

---

## Loading and Skeleton Screens

- Skeleton screens match the layout of the content they replace — same proportions, not generic bars
- Skeleton shimmer animation: left-to-right gradient sweep, 1.5–2s loop, `ease-in-out`
- Never show a skeleton for content that loads in under 300ms — the flash of skeleton is worse than the wait
- Transition from skeleton to content: fade, not a hard swap

---

## Reduced Motion

All animations must respect `prefers-reduced-motion: reduce`.

When reduced motion is active:
- Duration tokens collapse to `0ms` (instant)
- Translate/scale effects are removed; opacity transitions only are acceptable
- Stagger animations are disabled (all elements appear at once)
- Skeleton shimmer animation is replaced with a static skeleton

Implementation (CSS):
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Scroll and Parallax

- Smooth scroll for in-page navigation (`scroll-behavior: smooth`)
- Parallax effects: use sparingly, only on hero/decorative sections
- Parallax must be disabled under `prefers-reduced-motion`
- Horizontal scroll within containers: indicate with a visible scrollbar or a gradient fade-off edge
- Full-page horizontal scroll: never

---

## Transitions Between States

| State change                | Transition                                               |
|-----------------------------|----------------------------------------------------------|
| Loading → Content           | Fade out skeleton, fade in content (`duration-base`)     |
| Empty → Populated           | Staggered entry of list items                            |
| Error → Retry               | Error state fades; loading state appears                 |
| Expanded → Collapsed        | Height animates, content fades (`duration-slow`)         |
| Page A → Page B (web SPA)   | Outgoing fades/slides out; incoming fades/slides in      |
| Screen A → Screen B (mobile)| Platform default (iOS push, Android slide/fade)         |
