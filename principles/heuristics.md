# Heuristics — Applied

Nielsen's 10 heuristics, operationalised as concrete design decisions. This is not a reference list; it's a set of standing rules derived from each principle. When reviewing a design, use these to diagnose problems, not to score compliance.

---

## 1. Visibility of System Status

*Always keep the user informed about what is happening, within reasonable time.*

**Applied rules:**
- Every action that takes more than 300ms must show a loading indicator
- Skeleton screens are preferred over spinners for content areas (they reduce perceived wait time and maintain layout stability)
- Spinners are acceptable for isolated actions (e.g. a button submitting a form)
- Progress indicators (stepped or percentage) are required for any multi-stage process
- State changes (saved, updated, sent) must confirm with visible feedback, not silence
- Network errors must surface — never silently fail

**See also:** [`/patterns/loading-states.md`](../patterns/loading-states.md)

---

## 2. Match Between System and Real World

*Use language and concepts familiar to the user, not system-oriented ones.*

**Applied rules:**
- Labels use user vocabulary, not product/technical vocabulary (e.g. "Send" not "Submit payload")
- Icons used without labels must pass the recognition test: if a reasonable first-time user wouldn't recognise it immediately, add a label
- Dates, currencies, and measurements match the user's locale — never hardcode format
- Error messages describe what happened in plain language, not error codes or stack traces

---

## 3. User Control and Freedom

*Provide clearly marked emergency exits and support undo.*

**Applied rules:**
- Destructive actions (delete, archive, send) require confirmation at minimum; undo is preferred where technically feasible
- Modals and drawers must be dismissible by: close button, background tap/click, and Escape key
- Multi-step flows must allow backwards navigation unless there is an explicit, user-understood reason they cannot (e.g. payment completed)
- "Cancel" should always be available and visually prominent enough to find quickly

**See also:** [`/patterns/modals.md`](../patterns/modals.md)

---

## 4. Consistency and Standards

*Users should not have to wonder whether different words, situations, or actions mean the same thing.*

**Applied rules:**
- Interaction patterns for the same component type must be identical across the product — no bespoke behaviour for "special cases" without a decision log entry
- Colour has consistent semantic meaning: use the token system, don't override for aesthetics
- "Primary action" is always the rightmost or bottom-most button in a set (following platform conventions)
- Button hierarchy: primary / secondary / tertiary — always applied in the same order

**See also:** [`/foundations/tokens.md`](../foundations/tokens.md)

---

## 5. Error Prevention

*Design carefully to prevent problems from occurring in the first place.*

**Applied rules:**
- Destructive or irreversible actions must be behind at least one additional confirmation step
- Forms validate inline (on blur, not on submit) to catch errors before submission
- Date pickers and constrained inputs prevent invalid values at entry, not after
- If an action is unavailable, grey it out with a tooltip explaining why — don't hide it unless there is a strong reason

**See also:** [`/patterns/forms.md`](../patterns/forms.md)

---

## 6. Recognition Rather Than Recall

*Minimise the user's memory load. Make objects, actions, and options visible.*

**Applied rules:**
- Navigation is always visible (or accessible in one tap/click) — users should never have to remember how to get somewhere
- Previously entered values are preserved across sessions where it makes sense (search history, last used filters)
- Contextual help appears near the relevant element, not in a separate help section
- If a user must complete a multi-step task, a persistent progress indicator shows where they are and what remains

---

## 7. Flexibility and Efficiency of Use

*Accelerators — unseen by novice users — may speed up interaction for experts.*

**Applied rules:**
- Keyboard shortcuts are implemented for power-user workflows (document them in onboarding or a `?` shortcut overlay)
- Search is always available for navigating large content sets — do not rely solely on browse
- Filters and sorting options are persistent across sessions where technically feasible
- Bulk actions are provided when users are likely to repeat the same action on multiple items

---

## 8. Aesthetic and Minimalist Design

*Dialogues should not contain irrelevant or rarely needed information.*

**Applied rules:**
- Every element on screen must earn its place — if you cannot explain why it is there, remove it
- Secondary information lives in progressive disclosure (expandable sections, details pane, tooltip) — not in the primary view
- Forms collect only the information required for the task at hand; optional fields are clearly marked
- Empty space is intentional — crowding is a design failure, not a space-saving feature

---

## 9. Help Users Recognise, Diagnose, and Recover from Errors

*Error messages should be expressed in plain language, indicate the problem, and constructively suggest a solution.*

**Applied rules:**
- Error messages follow the structure: what happened + why (if useful) + what to do next
- Inline form errors appear adjacent to the field that caused them, not only at the top of the form
- System-level errors (network down, service unavailable) offer a concrete action: retry, go back, contact support
- Error states have distinct visual treatment (colour, icon) that does not rely on colour alone

**See also:** [`/foundations/accessibility.md`](../foundations/accessibility.md), [`/patterns/forms.md`](../patterns/forms.md)

---

## 10. Help and Documentation

*Even though it is better if the system can be used without documentation, it may be necessary.*

**Applied rules:**
- The primary UI should not require documentation to use for standard tasks — if users consistently reach for help, the UI needs to be fixed first
- Contextual help (tooltips, inline hints) is preferred over a separate help section
- Onboarding flows are progressive — introduce features at the point of first relevance, not all upfront
- When documentation is needed, it is written in the same plain language as the UI

---

## Using this file in reviews

When reviewing a design or conducting a heuristic evaluation, work through each section above and note: ✅ met, ⚠️ partial, ❌ not met. Flag partials and failures for resolution before handoff. A product with a mix of ✅ and ⚠️ is normal; ❌ should block release unless there is a documented exception.
