# Verification and adversarial testing

## Build and browser protocol

1. Inspect project scripts and run relevant lint, typecheck, unit tests and build. Never invent success or silence failing commands.
2. Start actual app with documented setup. Use available browser tooling (Playwright or equivalent). Inspect affected routes on desktop and mobile; themes when supported. Capture screenshots where possible.
3. Compare actual render to brief, tokens and existing UI. Review hierarchy, spacing, content, overflow, focus and responsive behavior. Fix observed issues and re-render.
4. Exercise primary action, cancel, retry, empty/error, pending, permissions and relevant data boundaries. Check console/network errors and server-confirmed outcomes.
5. Test keyboard (Tab, Shift+Tab, Enter, Space, Escape, arrows as appropriate), focus restoration, touch alternatives, reduced motion and rapid repeated input.
6. Run automated accessibility checks if available/approved. Manual checks still required where possible.
7. Inspect diff for unrelated changes, dependency/license impact, security and regressions. Re-run affected checks.

## Stress fixtures

Use local test data or a temporary development fixture, never replace production data. Do not add a permanent public demo toggle unless requested.

| Data class | Cases |
|---|---|
| Name/label | empty, one character, 100-character string, long unbreakable token |
| Language | Turkish diacritics, CJK, RTL, emoji, combining marks |
| Numeric | zero, negative, very large, decimals, null, missing, NaN where possible |
| Collection | empty, one, many, duplicates, thousands where realistic |
| Time | missing, invalid, different timezone, boundary dates |
| Network | slow, offline, failure, retry, stale response, cancellation |
| Media | broken image, unexpected aspect, long filename |
| Interaction | double click, rapid toggle, keyboard-only, drag cancel, Escape |
| Layout | 320px, 390px, 768px, 1440px, 200% zoom, landscape, virtual keyboard |
| Theme | light/dark, high contrast where supported, reduced motion |

Observe actual failures: clipping, overlap, inaccessible name, hidden action, incorrect formatting, wrong focus, layout jump, stuck pending, duplicate mutation. Fix root cause; avoid indiscriminate overflow hiding or arbitrary truncation.

## Quality gates

Critical: broken task, unsafe destructive action, fake result, blocking keyboard issue, inaccessible critical control, unauthorized data exposure.
High: severe responsive overflow, focus loss, unreadable contrast, stale or incorrect data, repeated request.
Medium: inconsistent component state, visual hierarchy, copy, avoidable motion, measurable performance issue.
Low: minor spacing, aesthetic details, nonblocking polish.

Audit format: severity + file:line or screenshot + observed evidence + specific repair. For motion compare existing and proposed behavior. For implementation report changed files/features, commands run and pass/fail/skip. If browser, dependency installation or real device is unavailable, explicitly state it; static inspection is not a visual test.
