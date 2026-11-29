# Specialist routing and concrete behavior recipes

Use a compatible installed equivalent first. Choose one candidate, not an entire bundle. Inspect version, package availability and license before new adoption. Package names below are common identifiers, not a promise about every version.

| Task | Candidate | Recipe |
|---|---|---|
| Toast | Sonner (sonner) | One provider/Toaster; stable IDs for pending→success/error; stack limits; actionable errors |
| Drawer | Existing drawer, Base UI where supported, Vaul (vaul) | Portal, labelled title, overlay, scroll containment, dismiss/restore; check Vaul maintenance for new projects |
| Palette | cmdk | Dialog + input + grouped results + keyboard selection; Escape; focus opener |
| OTP | input-otp | Logical input, paste entire code, one-time-code autocomplete, no auto-submit duplicates |
| Number | @number-flow/react or compatible NumberFlow | Animate numeric delta with explicit locale/units; align tabular numerals; stable width |
| Motion | motion | CSS first; use motion values/springs for complex layout or gestures |
| Text effects | Torph | Reserve for rare meaningful change; keep accessible stable text |
| Dev controls | Leva | Development/prototype tuning; don't expose admin/debug knobs by accident |
| Globe | Cobe | Lazy load; visible static fallback; pause when offscreen |
| OG image | Satori | Render controlled HTML/CSS to SVG; test font and layout support |
| Code highlight | Shiki | Cache highlighting; escape untrusted input; readable fallback |
| Static charts | Recharts | Responsive container, labels, units, data alternative |
| Live charts | Liveline | Timestamp ordering, bounded buffer, visible freshness and pause |
| Drag | dnd kit | Stable IDs, keyboard sensors, live announcements, non-drag alternative |
| Virtual lists | Virtuoso / TanStack Virtual | Measure, overscan, stable keys, scroll anchoring, focus retention |
| Data grid | TanStack Table | Separate column definitions, sort/filter state, actual row IDs |
| Server state | TanStack Query | Query keys, stale/error, cancellation and mutation invalidation |
| Forms | React Hook Form / TanStack Form | Field-level errors, reset strategy, schema at trust boundary |
| Shared client state | Zustand | Select narrowly; keep server cache separate |
| Classes | clsx | Conditional class composition rather than tangled ternaries |
| Variants | CVA | Typed size/intent/state combinations with defaults |
| Theme | next-themes where compatible | Avoid flash; stable initial markup; respect system setting |
| Icons | Lucide or installed family | One family, consistent stroke and size, decorative aria-hidden |

## Toasts

Feedback must match the outcome. Announce success only after confirmed response. A mutation can use one toast ID across phases to avoid stacking duplicates. Show field errors inline, not only in ephemeral toasts; persistent or critical failures belong in an alert or status area. Never put essential information exclusively in a timed message. Provide dismiss/action labels. On rapid bursts, group or cap notifications; ensure pointer and keyboard users can reach actions.

## Dialogs, drawers and menus

Distinguish modal from nonmodal content. Modal: accessible title, initial focus, trap, background inertness, Escape policy, restore focus, scroll lock without page jump. Nonmodal: do not trap or block background unnecessarily. Use logical focus order and anchor-positioned surfaces; menus are actions, selects are values. Never invent ARIA roles for a generic click div. Mobile sheet needs a close button and scrollable content; gesture is optional, not the sole exit.

## Search and command palettes

Search normalizes case and whitespace, keeps stable IDs, and handles loading, no results and errors. Debounce expensive server calls; cancel or ignore stale responses. Distinguish selected result from active keyboard option. Enter executes only the intended result; modifier keys and Escape respect nested interactions. Do not capture typing shortcuts while user edits unrelated inputs. Keep command names verb-first.

## Forms and OTP

Prefer native input behavior including selection, paste, password manager and autocomplete. Use inputmode for numeric keyboard without coercing identifiers to numbers. Client validation helps usability; server validation remains authoritative. Display errors beside controls, preserve user entries, guard duplicate submissions, focus first invalid field. OTP supports pasting complete codes and backspace without fighting cursor.

## Data and charts

Choose visual encoding by question: time series→line; category comparison→bar; distribution→histogram/box when supported; relationship→scatter; part-to-whole→simple proportional graphic with labels. Avoid misleading truncated bar baselines; disclose deliberate axis transformations. Label units and time zone; distinguish zero from missing. Tooltips supplement visible information, never replace it. Use locale formatting. Data grids need sticky headers only when beneficial, predictable sorting, empty/error states and accessible row actions. Large data sets use server pagination or virtualization based on measurement, not arbitrary thresholds.
