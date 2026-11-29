# Accessibility and interaction contract

Target WCAG 2.2 AA unless the project specifies otherwise. Rules below are implementation checks, not a certification.

## Semantics and focus

Use button for action, anchor/router link for navigation, headings in logical hierarchy, nav/main landmarks and skip link when appropriate. Give icon-only buttons accessible names; hide decorative icons and imagery from assistive tech. Meaningful images require useful alt; decorative images use empty alt. Captions/transcripts for meaningful media where applicable. Never attach click-only behavior to generic div/span when native elements fit.

Maintain visible focus-visible styling; no outline removal without replacement. Focus order follows task order. Sticky bars must not cover focused controls. Modal focus moves inside and returns to opener; Escape dismisses when appropriate. Never create a keyboard trap outside intentional modal scope. Menus and tabs support conventional keyboard movement; use established primitives. Live status uses a polite announcement for routine updates, assertive only for urgent information. Avoid announcing every streaming token.

## Forms

Visible associated labels, meaningful name, correct type/inputmode/autocomplete. Placeholder is example, not label. Allow paste including passwords and OTP; avoid needless spellcheck for identifiers. Associate help and errors using accessible descriptions; aria-invalid when invalid. On submit, expose field errors and move focus to first invalid control or error summary as appropriate. Keep input after recoverable failure. Disable/guard only during genuinely unavailable or pending operations; show progress; prevent repeated mutations. Warn about unsaved edits when they would be lost.

## Targets and contrast

Normal text 4.5:1, large text 3:1, relevant non-text UI 3:1, applying WCAG exceptions. Minimum target size 24×24 CSS px under WCAG 2.2 AA subject to exceptions; aim for 44×44 touch targets where feasible. Use adequate spacing. Color cannot be sole indicator. Test both themes, focus, error and selected states. Support text zoom and 320px reflow where applicable; never disable user zoom. Drag and multipoint gestures need alternatives unless essential.

## Interaction state matrix

| State | Requirement |
|---|---|
| Rest | Clear label, purpose and affordance |
| Hover | Pointer feedback, not sole way to discover information |
| Focus | Visible, not obscured, keyboard reachable |
| Press/active | Immediate feedback and no geometry jump |
| Disabled | Actual behavior blocked and reason available when useful |
| Pending | Progress, prevent duplication, preserve content |
| Error | Specific problem, recoverable next step, appropriate announcement |
| Success | Confirm actual outcome, not merely click |
| Empty | Explain absence and meaningful next action |

Destructive actions require proportionate confirmation or undo. Button text names consequence. Permission checks on server are mandatory even if UI hides actions. Use URL state for meaningful shareable filters/navigation; preserve expected back behavior and native link affordances. Run automated accessibility checks where feasible plus manual keyboard inspection; report assistive-tech checks only if actually performed.
