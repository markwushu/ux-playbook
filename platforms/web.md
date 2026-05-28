# Web Platform

Conventions specific to web products. These complement the foundations and principles layers — they cover browser and desktop/responsive-web behaviours that don't apply on native mobile.

---

## Grid and Breakpoints

### Breakpoints

| Name   | Min width | Typical device context       |
|--------|-----------|------------------------------|
| `xs`   | 0px       | Mobile portrait              |
| `sm`   | 480px     | Mobile landscape             |
| `md`   | 768px     | Tablet portrait              |
| `lg`   | 1024px    | Tablet landscape / small desktop |
| `xl`   | 1280px    | Desktop                      |
| `2xl`  | 1536px    | Wide desktop                 |

**Rule:** Design mobile-first. Breakpoints add complexity — use as few as the layout requires.

### Container widths

| Breakpoint | Max content width | Horizontal padding |
|------------|-------------------|--------------------|
| `xs–sm`    | 100%              | 16px               |
| `md`       | 100%              | 24px               |
| `lg`       | 960px             | 32px               |
| `xl`       | 1200px            | 40px               |
| `2xl`      | 1400px            | 48px               |

### Column grid

- Mobile: 4 columns, 16px gutters
- Tablet: 8 columns, 24px gutters
- Desktop: 12 columns, 24px gutters

---

## Navigation

- Primary navigation is persistent on desktop (sidebar or top nav)
- On mobile, primary nav collapses to a hamburger/drawer or bottom tab bar (prefer bottom tab bar for frequent destinations)
- Active state in navigation must be visually clear — not only colour
- Navigation items are limited to 5–7 primary destinations; everything else is secondary or contextual
- Deep navigation hierarchies (>3 levels) are a UX smell — reconsider the IA before implementing

**See also:** [`/patterns/navigation.md`](../patterns/navigation.md)

---

## Hover States

- All interactive elements have a hover state
- Hover states use the `color-interactive-hover` token — no ad-hoc colour choices
- Hover transitions use `duration-fast` (100ms) — snappy, not dramatic
- Cursor: `pointer` on clickable elements, `default` on non-interactive, `text` on text inputs, `not-allowed` on disabled

---

## Scroll Behaviour

- `scroll-behavior: smooth` for in-page anchor links
- Infinite scroll: show total count and a manual load-more option as fallback (screen readers, slow connections)
- Sticky elements (headers, nav, CTAs) must not eat more than 15% of the viewport height on mobile
- Horizontal scroll within a component is acceptable (carousels, tables); full-page horizontal scroll is never acceptable

---

## Focus Management

- On route change (SPA), focus moves to the page heading or a logical landmark — never stays on the trigger element
- On modal open, focus moves to the first focusable element or the modal heading
- On modal close, focus returns to the element that triggered the modal

---

## Responsive Images

- Always use `srcset` and `sizes` for content images
- `loading="lazy"` for below-the-fold images
- `loading="eager"` for above-the-fold hero images (and provide width/height to prevent layout shift)
- `alt` text is always present and meaningful

---

## Web-specific Heuristic Notes

- Tooltips (`title` attribute) are inaccessible on touch devices — use a custom tooltip or a visible label instead
- `placeholder` text is not a substitute for a label — always use `<label>`
- External links should open in a new tab with a visual indicator (icon) and `aria-label` noting they open externally
- Form autofill should be enabled, not suppressed, unless there is a security reason

---

## Performance Baseline

These are guardrails, not targets:

| Metric                          | Target          |
|---------------------------------|-----------------|
| Largest Contentful Paint (LCP)  | < 2.5s          |
| Interaction to Next Paint (INP) | < 200ms         |
| Cumulative Layout Shift (CLS)   | < 0.1           |
| First Contentful Paint (FCP)    | < 1.8s          |

Images and fonts are the most common causes of poor LCP and CLS. Reserve space for images before they load. Self-host or preconnect to font origins.
