# Accessibility

**Baseline: WCAG 2.1 AA.** This is the floor, not the ceiling. Where WCAG AA is straightforward to exceed, exceed it.

These are standing rules applied to every project unless a decision log entry documents a specific, justified exception.

---

## Colour Contrast

| Context                          | Minimum ratio | Target   |
|----------------------------------|---------------|----------|
| Body text (< 18px / < 14px bold) | 4.5:1         | 7:1      |
| Large text (≥ 18px / ≥ 14px bold)| 3:1           | 4.5:1    |
| UI components and graphics       | 3:1           | —        |
| Placeholder text                 | 4.5:1         | —        |
| Disabled states                  | No requirement (but aim for visibility) | — |

**Rule:** Colour alone never conveys state. Always pair with at least one of: icon, pattern, label, or shape.

---

## Touch and Click Targets

| Platform | Minimum target size | Notes                                  |
|----------|---------------------|----------------------------------------|
| Mobile   | 44×44px             | iOS HIG and Material 3 recommendation  |
| Tablet   | 44×44px             | Same as mobile                         |
| Web      | 24×24px (WCAG 2.5.5)| Prefer 44×44px for primary actions     |

**Rule:** Visual size and tap target size are different things. A 24px icon can have a 44px tap area via padding. Always ensure tap areas do not overlap with adjacent targets.

---

## Keyboard Navigation (Web)

- All interactive elements are reachable and operable via keyboard alone
- Focus order follows a logical reading order (typically left-to-right, top-to-bottom)
- Focus state is always visible — never `outline: none` without a custom focus style
- Modals trap focus while open and return focus to the trigger element on close
- Skip-to-content link is present on all pages with repeated navigation

**Focus style minimum:** 2px solid outline at 3:1 contrast against adjacent colours.

---

## Screen Reader Support

- All images have descriptive `alt` text; decorative images have `alt=""`
- Icon-only buttons have `aria-label` or a visually hidden label
- Form inputs are associated with labels via `for`/`id` or `aria-labelledby`
- Error messages are associated with their input via `aria-describedby`
- Live regions (`aria-live`) are used for dynamic content updates (toasts, status messages)
- Heading hierarchy is logical (no skipped levels)

---

## Motion and Animation

- `prefers-reduced-motion` is respected on all animated elements
- When reduced motion is set, animations either collapse to instant or are replaced with a fade
- Parallax, autoplay video, and large-scale motion effects have explicit reduced-motion overrides

---

## Forms

- All required fields are marked (both visually and via `aria-required`)
- Error states are announced to screen readers, not just visually indicated
- Autocomplete attributes are applied to appropriate inputs (name, email, address, etc.)
- Input type is always set correctly (`type="email"`, `type="tel"`, etc.) to trigger appropriate mobile keyboards

---

## Colour Use in Data and Status

- Charts and data visualisations never rely on colour alone to encode information (use shape, label, pattern)
- Status indicators (success, error, warning) always include an icon or text alongside colour

---

## Testing checklist

Before considering any project accessible:

- [ ] Automated scan passing (Axe, Lighthouse) — catches ~30% of issues
- [ ] Keyboard navigation tested manually (Tab, Shift+Tab, Enter, Space, Escape, arrow keys)
- [ ] Tested with VoiceOver (iOS + macOS) or NVDA (Windows)
- [ ] Colour contrast checked for all text and UI elements
- [ ] Touch targets verified on a real device, not just in DevTools
- [ ] `prefers-reduced-motion` tested (enable in OS accessibility settings)
