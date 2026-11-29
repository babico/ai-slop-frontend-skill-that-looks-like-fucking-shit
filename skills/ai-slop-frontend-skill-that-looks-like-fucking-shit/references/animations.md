# Motion and gesture implementation

## Decision gate

First identify purpose: feedback, continuity, state, explanation or rare delight. If no purpose, omit. Frequent keyboard actions and repetitive controls should feel instantaneous; small visual feedback may be appropriate but cannot delay operation. Hover feedback is optional and must not be essential. Save elaborate motion for rare experiences, onboarding or marketing.

## Tool and timing

Use CSS transitions for simple state changes, CSS keyframes only for predetermined non-interactive sequences, WAAPI for imperative control when needed, Motion for springs, layout, exit and gesture orchestration. Reuse existing motion tokens.

| Interaction | Starting range |
|---|---|
| Press feedback | 90–150ms |
| Hover/color | 100–180ms |
| Tooltip/popover | 120–200ms |
| Dropdown/select | 150–220ms |
| Modal | 180–300ms |
| Large sheet | 250–450ms |
| Rare explanatory sequence | As needed; provide controls |

Use fast-start ease-out for entrances and responsive exits, smooth ease-in-out for movement, linear for literal progress. Example local defaults:
```css
:root {
  --ease-ui: cubic-bezier(.2,.8,.2,1);
  --ease-move: cubic-bezier(.65,0,.35,1);
  --ease-sheet: cubic-bezier(.3,.7,0,1);
}
.control { transition: background-color 140ms ease, transform 120ms var(--ease-ui); }
.control:active { transform: scale(.98); }
@media (prefers-reduced-motion: reduce) {
  .control { transition: none; transform: none; }
  .control:active { transform: none; }
}
```
Use only when press scaling suits the control; preserve focus and target geometry. No transition:all. Prefer transform/opacity for movement, profile paint/layout properties. Height animation may be warranted in accordions; measure and avoid expensive per-frame layout. Never enter from scale(0) for ordinary overlays; use a subtle scale or small offset with opacity. Anchored menus originate near trigger; centered modal stays centered. Exit along coherent direction. Do not animate reading data gratuitously.

## Interruptibility

Rapid toggles must retarget from current value; avoid restarting keyframes. Motion cannot block new user actions. A tooltip group can shorten delay after the first tooltip. Use stable layout and avoid moving neighboring controls on hover. State changes must be correct even if animation is skipped or canceled.

## Drag and swipe

1. Tracking: pointer position maps directly to visual position; avoid smoothing lag, per-move React renders, parent-wide CSS variable changes. Capture pointer when appropriate; release on cancel/up.
2. Bounds: use constrained travel or modest resistance beyond the edge. Preserve native scrolling in the perpendicular axis with appropriate touch-action.
3. Release: use a velocity-aware spring or short transition; distance OR purposeful flick may choose a destination. A reasonable starting dismissal threshold is 40–50% travel, then tune using real testing. Derive overlay opacity from drag progress, not an independent timer.
4. Interruption: allow re-grab mid-settle. A canceled drag snaps back promptly. Keyboard/button dismissal does not need bounce.
5. Accessibility: equivalent tap and keyboard actions, labelled close controls, focus restoration and no gesture-only essential action.

Prefer a maintained compatible drawer primitive for sheets. A hold-to-confirm indicator should track elapsed time linearly, cancel promptly on release and have an accessible alternative; never substitute a gesture for explicit destructive confirmation.

## Reduced motion and mobile

Honor prefers-reduced-motion at component level, disable parallax, loops and nonessential transforms; retain direct manipulation and meaningful instant feedback. Gate ornamental hover with hover:hover and pointer:fine. Do not remove focus styles. Test rapid toggles, mid-animation reversal, pointer cancel, interrupted exit, scroll conflict, touch and reduced-motion. Real-device testing is valuable; do not claim it if unavailable.
