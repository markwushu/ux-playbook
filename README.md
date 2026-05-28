# UX Playbook

A working reference for design and development decisions across web, mobile, and tablet products. Opinionated by design. Maintained to stay useful, not comprehensive.

---

## Purpose

This playbook exists to answer one question at the start of every project: *what are the standards we're designing to?*

It is not a textbook. It does not try to cover everything. It captures the principles, patterns, and decisions that appear repeatedly across projects and codifies them so they don't have to be re-litigated each time.

When in doubt, this is the source of truth. When a project needs to diverge, the decision goes in [`/decisions`](./decisions/).

---

## How to use this

**Starting a new project:** Reference this repo in your `CLAUDE.md` or project prompt:

```
Refer to the UX Playbook at https://github.com/[your-handle]/ux-playbook for all design standards,
component conventions, and platform-specific rules. Follow these as defaults. Any overrides for
this project are documented in /decisions/[project-name].md.
```

**During a project:** If a decision conflicts with playbook guidance, make the call and document it in `/decisions/`. If the same deviation appears across multiple projects, update the playbook.

**Updating the playbook:** PRs welcome (for collaborators). All substantive changes should include a one-line rationale. See [Contributing](#contributing).

---

## Structure

```
ux-playbook/
├── README.md                    ← You are here
│
├── foundations/
│   ├── tokens.md                ← Spacing, typography scale, colour system, elevation
│   ├── grid.md                  ← Layout grid, breakpoints, container widths
│   └── accessibility.md         ← WCAG baseline, specific rules always applied
│
├── platforms/
│   ├── web.md                   ← Web-specific conventions (navigation, scroll, hover)
│   ├── mobile.md                ← iOS/Android considerations, gestures, touch targets
│   └── tablet.md                ← Adaptive layouts, split views, pointer vs touch
│
├── principles/
│   ├── heuristics.md            ← Nielsen's 10 heuristics, operationalised not listed
│   └── interaction.md           ← Animation, timing, transitions, feedback loops
│
├── patterns/
│   ├── navigation.md            ← Nav bars, tabs, drawers, breadcrumbs
│   ├── forms.md                 ← Inputs, validation, error states, submission
│   ├── cards.md                 ← Card anatomy, variants, interaction states
│   ├── modals.md                ← Dialogs, sheets, drawers, alerts
│   ├── empty-states.md          ← First use, no results, errors
│   └── loading-states.md        ← Skeletons, spinners, progressive loading
│
└── decisions/
    ├── _template.md             ← Copy this for each project override
    └── README.md                ← Index of all project decisions logged
```

---

## Scope

- **In scope:** Web, mobile (iOS-first, Android-considered), tablet. Responsive and adaptive layouts. Interaction and micro-animation. Accessibility. Component-level pattern guidance.
- **Out of scope:** Brand identity, illustration style, copy/tone of voice (unless a project-specific decision brings them in).

---

## Versioning

No semantic versioning. Changelog at the top of any file that changes significantly. The git history is the full record.

---

## Contributing

Open a PR or raise an issue. For quick fixes (typos, clarifications), commit directly. For structural changes or new sections, open a discussion first.

---

*Last reviewed: May 2026*
