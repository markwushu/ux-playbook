# UX Playbook — Claude Code Context

## What this repo is

A static GitHub Pages site serving as a personal UX reference for web and mobile product design. No build step, no framework, no dependencies beyond marked.js (loaded from CDN).

Live at: https://markwushu.github.io/ux-playbook

---

## Structure

```
ux-playbook/
├── index.html                   ← Entire site shell: layout, CSS, JS, nav
├── README.md                    ← Repo overview and usage instructions
│
├── foundations/                 ← Base design language
│   ├── tokens.md                ← Spacing, type scale, colour, elevation, motion
│   ├── grid.md                  ← Layout grid and breakpoints (stub)
│   └── accessibility.md         ← WCAG baseline and testing checklist
│
├── platforms/                   ← Platform-specific conventions
│   ├── web.md                   ← Breakpoints, grid, nav, hover, scroll, perf
│   ├── mobile.md                ← Touch targets, gestures, iOS/Android notes
│   └── tablet.md                ← Adaptive layouts (stub)
│
├── principles/                  ← Design thinking and interaction rules
│   ├── heuristics.md            ← Nielsen's 10 heuristics, operationalised
│   └── interaction.md           ← Animation, timing, easing, micro-interactions
│
├── patterns/                    ← Component-level guidance
│   ├── forms.md                 ← Full spec: states, validation, error messages
│   ├── navigation.md            ← Stub
│   ├── cards.md                 ← Stub
│   ├── modals.md                ← Stub
│   ├── empty-states.md          ← Stub
│   └── loading-states.md        ← Stub
│
└── decisions/                   ← Per-project overrides and extensions
    ├── README.md                ← Index of all logged decisions
    └── _template.md             ← Copy this to start a project decision log
```

---

## How the site works

`index.html` is the entire application:

- **CSS** at the top in a `<style>` block — CSS custom properties (tokens) defined in `:root`, then component styles below
- **HTML** is a fixed sidebar + scrollable main area
- **JS** at the bottom — fetches `.md` files on demand, renders them via `marked.js`, handles hash-based routing and active nav state

Content lives entirely in the `.md` files. The site fetches them at runtime — no content is embedded in `index.html`.

---

## Making changes

### Layout and visual changes
Edit `index.html` only. Key values to know:

| Thing to change | Where in index.html |
|-----------------|---------------------|
| Main content width | `#main { max-width: ... }` |
| Sidebar width | `:root { --sidebar-w: ... }` |
| Body text line length | `#content p { max-width: ... }` (in `ch` units) |
| Colours | `:root` block — all named as `--ink`, `--paper`, `--brand`, etc. |
| Font | `:root { --font-sans: ... }` |
| Spacing / padding | `#main { padding: ... }` (top / left-right / bottom) |

### Content changes
Edit the relevant `.md` file directly. Markdown renders automatically — no rebuild needed.

### Adding a new page
1. Create the `.md` file in the appropriate folder
2. Add a `<button>` entry in the sidebar `<nav>` in `index.html`, following the existing pattern

### Expanding a stub
Stubs contain a `> **Status: Stub**` blockquote listing the sections to write. Remove the blockquote when the file has real content, and remove the `status-stub` badge from its nav entry in `index.html`.

---

## Deployment

Push to `main`. GitHub Pages deploys automatically. No build step required.

```bash
git add .
git commit -m "your message"
git push
```

---

## What not to do

- Do not introduce a build system, bundler, or package.json unless explicitly asked
- Do not move CSS out of index.html into a separate file unless explicitly asked
- Do not change the markdown file structure without also updating the sidebar nav in index.html
- Do not hardcode colours or spacing values in component styles — use the CSS custom properties defined in `:root`
