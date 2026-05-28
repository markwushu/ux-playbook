# Mobile Platform

Conventions for mobile products (iOS-first, Android-considered). Where the two platforms diverge meaningfully, both are documented. Where they align, a single rule applies.

---

## Touch Targets

| Element type          | Minimum size | Notes                                      |
|-----------------------|--------------|--------------------------------------------|
| Primary actions       | 44×44px      | Buttons, CTAs, navigation items            |
| Secondary actions     | 44×44px      | Still apply minimum even if visually smaller |
| Icon buttons          | 44×44px      | Tap area via padding, not visual size      |
| List items            | 44px height  | Full-width tap area                        |
| Inline links in text  | Avoid        | Prefer a separate button or action row     |

**Rule:** Adjacent tap targets must have at least 8px of space between them to prevent mis-taps.

---

## Gestures

### Standard gestures (always supported)

| Gesture          | Action                                         |
|------------------|------------------------------------------------|
| Tap              | Primary action / select                        |
| Long press       | Contextual menu (if applicable)                |
| Swipe left       | Reveal actions (delete, archive) in list items |
| Swipe right      | Navigate back (iOS)                            |
| Swipe up/down    | Scroll                                         |
| Pull to refresh  | Reload content (where content is time-sensitive) |
| Pinch            | Zoom (images, maps — not general UI)          |

**Rule:** Custom gestures are acceptable but must be discoverable (hint text, animation cue, or onboarding tip). Never rely on a gesture as the *only* way to perform an action.

### Platform conventions

| Behaviour           | iOS                        | Android                    |
|---------------------|----------------------------|----------------------------|
| Back navigation     | Swipe right edge           | Back button or gesture     |
| Modal dismiss       | Swipe down on sheet        | Back button or down gesture|
| Haptic feedback     | UIFeedbackGenerator        | VibrationEffect / HapticFeedbackConstants |

---

## Navigation Patterns

### Bottom tab bar
- Use for 3–5 primary destinations
- Active tab: icon + label, coloured with brand primary
- Inactive tabs: icon + label, muted colour
- Badge counts on tabs for unread/pending counts (cap display at 99+)

### Navigation stack (push/pop)
- Standard for hierarchical content
- Back button always visible; swipe-back always enabled (iOS)
- Title reflects current context, not the app name

### Modal / Sheet
- Used for: creating new content, filtering, contextual detail, confirmation
- Not used for: primary navigation, replacing screens mid-flow
- Sheets (half-screen, full-screen) preferred over full modals on mobile
- Always dismissible by: drag handle + swipe down, or explicit close button

**See also:** [`/patterns/navigation.md`](../patterns/navigation.md)

---

## Typography on Mobile

- Body text minimum: 15px / 17sp
- Line height: 1.5× for body, tighter (1.1–1.2×) for headings
- On iOS: support Dynamic Type (size classes) — never hardcode font sizes without a Dynamic Type fallback
- On Android: use `sp` units (not `dp`) for all text to respect system font size preferences

---

## Status Bar and Safe Areas

- Always respect safe area insets (`safeAreaInsets` on iOS, `WindowInsetsCompat` on Android)
- Interactive elements must never be placed behind the home indicator (iOS) or navigation bar (Android)
- Status bar colour should be considered for immersive screens (video, photos)

---

## Keyboards and Input

- Input `type` and `inputmode` always set correctly to trigger the right keyboard:
  - `email` → email keyboard
  - `tel` → number pad
  - `number` → numeric keyboard
  - `url` → URL keyboard
- Scroll view adjusts when keyboard appears — content should never be obscured by the keyboard
- Return key label should reflect the action: "Search", "Next", "Done", "Send"
- Auto-capitalisation and auto-correct disabled on inputs where they would be disruptive (passwords, codes, usernames)

---

## Feedback and State

- Haptic feedback on: successful primary actions, errors, destructive confirmations
- Visual feedback on every tap (pressed state) — no element should feel unresponsive
- Loading states are inline (skeleton or spinner within the element) — never block the whole screen unless content cannot be partially shown

---

## Platform-specific Notes

### iOS
- Follow Apple's Human Interface Guidelines as a baseline — deviation requires justification
- System fonts (`SF Pro`) are default; custom fonts require Dynamic Type support
- Dark mode is expected and tested — no iOS app ships without dark mode support

### Android
- Material Design 3 is the baseline
- Back gesture compatibility is required for Android 13+
- Adaptive icons required for launcher

---

## Offline and Low Connectivity

- Apps with content should degrade gracefully offline: show cached content, not a blank screen
- Actions that require connectivity fail with a clear message and a retry option
- Long-running operations (uploads, sync) show progress and allow background completion where the platform supports it
