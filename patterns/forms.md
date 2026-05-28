# Pattern: Forms

Forms are where users take action. Every friction point is a drop-off point. These rules apply to all form implementations across web and mobile.

---

## Anatomy of a field

```
[Label]         ← Always visible, above the input
[Input]         ← The field itself
[Helper text]   ← Optional; appears below by default
[Error message] ← Replaces helper text when in error state
```

**Rule:** Placeholder text is not a label. It disappears on input and fails accessibility. Always use a visible label.

---

## Field states

| State     | Visual treatment                                             |
|-----------|--------------------------------------------------------------|
| Default   | Neutral border (`color-neutral-300`), label above            |
| Focus     | Brand border colour, focus ring (2px, `color-interactive`)   |
| Filled    | Neutral border; label remains above                          |
| Error     | Red border (`color-error`), error icon, error message below  |
| Disabled  | Reduced opacity (0.5), no interaction, `cursor: not-allowed` |
| Read-only | No border or subtle border, no focus state                   |

---

## Validation

- **Validate on blur** (when the user leaves the field), not on every keystroke
- The exception: password strength indicators can show on keystroke (they're additive, not error-triggering)
- **Validate on submit** as a final check — surface all errors, not just the first
- On submit with errors: scroll to the first error, focus it, show a summary if there are multiple errors
- **Never clear a field** to indicate an error — show the error alongside the entered value

---

## Error messages

Follow the structure: **what is wrong** + **how to fix it**.

| Bad | Better |
|-----|--------|
| "Invalid email" | "Enter a valid email address, like name@example.com" |
| "Required field" | "Enter your first name" |
| "Password too short" | "Password must be at least 8 characters" |

- Error messages appear below the field, not above or in a tooltip
- Error messages are associated with the input via `aria-describedby`
- Error icon is used alongside the red colour (never colour alone)

---

## Labels and optional fields

- All fields have visible labels, always
- Required vs optional: mark **optional** fields (not required — most fields should be required if they're asked for at all)
- Optional label: "(optional)" in muted text, appended to the label

---

## Input types

Always set the correct input type. On mobile this determines the keyboard shown; on desktop it enables browser autofill.

| Input              | Type / inputmode         |
|--------------------|--------------------------|
| Email              | `type="email"`           |
| Phone              | `type="tel"`             |
| Number (integer)   | `type="number"` or `inputmode="numeric"` |
| Decimal number     | `inputmode="decimal"`    |
| URL                | `type="url"`             |
| Password           | `type="password"`        |
| Search             | `type="search"`          |
| Date               | `type="date"` (or custom picker with accessible fallback) |

---

## Autocomplete

Apply `autocomplete` attributes to reduce manual entry:

| Field           | Attribute                  |
|-----------------|----------------------------|
| First name      | `autocomplete="given-name"` |
| Last name       | `autocomplete="family-name"` |
| Full name       | `autocomplete="name"`       |
| Email           | `autocomplete="email"`      |
| Phone           | `autocomplete="tel"`        |
| Address line 1  | `autocomplete="address-line1"` |
| City            | `autocomplete="address-level2"` |
| Postcode        | `autocomplete="postal-code"` |
| New password    | `autocomplete="new-password"` |
| Current password| `autocomplete="current-password"` |

---

## Multi-step forms

- Show a progress indicator (steps or percentage) — users need to know how far they are
- Allow backward navigation between steps unless the previous step is technically locked (e.g. payment processed)
- Preserve entered values when navigating between steps — never clear on back
- On mobile: each step is a separate screen, not an accordion on a single page

---

## Submission

- The submit button is disabled until required fields have content (or show errors on tap — choose one approach and apply it consistently)
- Show a loading state on the button during submission — prevent double-submission
- On success: clear the form and confirm with a visible success state, or navigate to a confirmation screen
- On failure: surface the error inline, maintain all entered values

---

## Sensitive inputs

- Password fields always include a show/hide toggle
- Do not disable paste in password fields — it prevents use of password managers
- Credit card fields are formatted as the user types (XXXX XXXX XXXX XXXX)
- OTP / verification code fields: one input that accepts the full code, or individual character inputs that auto-advance

---

## Form layout

- Single-column layouts are preferred on mobile — always
- Two-column layouts are acceptable on desktop for genuinely paired fields (first name / last name)
- Never use more than two columns for any form section
- Group related fields under a visible heading or subtle separator

**See also:** [`/principles/heuristics.md`](../principles/heuristics.md) — Heuristic 5 (Error Prevention), Heuristic 9 (Error Recovery)
