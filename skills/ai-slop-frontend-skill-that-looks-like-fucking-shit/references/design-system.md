# Design system: decisions and starting values

Apply existing brand tokens first. For greenfield designs, pick a coherent system from the product's context rather than treating these examples as themes to copy.

## Product direction matrix

| Product | Primary surface | Type and density | Visual emphasis |
|---|---|---|---|
| Infrastructure/storage | Inventory, health, incidents, jobs | 13–15px operational text, tabular numbers, compact 36–44px rows where usable | Critical state, capacity, next action |
| Finance/analytics | Balances, comparisons, trends | 14–16px text, aligned numeric columns | Values, units, changes; restrained status colors |
| Commerce | Products, availability, purchase | Readable 15–16px, image-led | Price, actual product imagery, decision |
| Editorial/portfolio | Narrative and work | 16–19px prose, intentional display scale | Content, rhythm, authentic imagery |
| Developer tool | Code, logs, configuration | 13–15px UI, mono only for code/IDs | Search, errors, command flow |
| AI workspace | Task, transcript, artifacts | 14–16px, generous reading line-height | Active work, results, approvals |
| Consumer utility | Immediate action or schedule | 16px body, comfortable touch targets | Next step and feedback |

These are starting points; use accessible sizes, support zoom, and validate actual content.

## Token contract

Keep semantic roles in one source of truth. Example CSS shape (illustrative, not a mandatory palette):
```css
:root {
  --surface: #fff;
  --canvas: #f5f7fa;
  --text: #17212b;
  --muted: #526273;
  --border: #d8dfe6;
  --accent: #1759a8;
  --on-accent: #fff;
  --focus: #1759a8;
  --danger: #a52222;
  --space-1: 4px; --space-2: 8px; --space-3: 12px;
  --space-4: 16px; --space-6: 24px; --space-8: 32px;
  --radius-sm: 4px; --radius-md: 8px; --radius-lg: 12px;
}
```
Adapt roles to domain, existing CSS naming, dark theme and contrast checks. Do not force white/blue or cream/serif as defaults. State colors must remain distinct without relying on color alone. Use surface layers, borders and spacing before shadows; use a limited elevation scale mainly for overlays. Buttons, inputs and cards should relate without sharing an indiscriminate radius.

## Typography

Use one family or a deliberate pair with complementary roles. Prioritize legibility, available font weights, locale coverage and licensing. Choose an intentional ratio (roughly 1.2 dense UI, 1.25 general, 1.33 expressive) and round to usable values. Example: 12/14/16/20/24/32/44px. Prefer size + weight + tone rather than a different size for every label. Normal reading line-height around 1.45–1.65; headings around 1.1–1.3 if glyphs fit. Typical prose measure 55–75 characters; adjust for language. Use tabular numerals for aligned data, monospace for code only when helpful. Avoid all-caps micro-labels and decorative eyebrows unless they convey structure.

## Layout

Identify the focal point before deciding grid. Use a coherent horizontal gutter and vertical spacing scale. Tight spacing binds related elements; larger gaps separate groups. Align text baselines and control edges. Let content determine width; use max-width for prose. For operational surfaces avoid huge padding and oversized titles. Use one clear primary action per task, place secondary actions nearby but visually subordinate. Support progressive disclosure for complex detail.

## Design memory

If the project already has design tokens or DESIGN.md, update that source only when justified by scope. For a new system that needs persistence, record palette roles, type roles, spacing, radius, elevation, motion, component conventions and page-specific deviations in a project-local design document with user approval where required. Do not pollute repositories with unnecessary planning files. Page overrides should not silently fork global tokens.

## UX copy

Use user vocabulary, concrete verbs and consistent labels: Save changes, Retry upload, Delete volume. Match action confirmation to the same verb. Explain what went wrong and how to recover. Empty states identify the missing content and useful next step. Avoid filler slogans, unsupported claims and arbitrary punctuation ornaments. Follow existing capitalization and localization conventions.
