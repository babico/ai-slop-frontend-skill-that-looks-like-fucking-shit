# Design system, typography and color

Start from existing tokens. For greenfield work define a semantic token contract for background/surface/text/muted/border/primary/focus/danger/warning/success; spacing; radius; type; elevation; motion. Map all themes to that contract. Keep raw colors at token definitions rather than scattered in components. Use DESIGN.md or equivalent only when consistent with project conventions; don't create a conflicting second source of truth.

Choose a clear hierarchy: primary task, supporting data, secondary actions. Design typography for content: legible body, restrained heading scale, tabular numerals for comparisons, monospace for code and identifiers. Use the existing brand font first; choose fallbacks and font-loading strategy deliberately. Avoid default font replacement without a reason.

| Product context | Direction |
|---|---|
| Operations / infrastructure | Compact readable rows, aligned numeric columns, visible status, actionable detail |
| Financial / analytics | Strong quantitative hierarchy, labeled axes, explicit units, consistent decimals |
| Consumer commerce | Product imagery, price and decision actions, predictable navigation |
| Editorial / marketing | Intentional type rhythm, strong content hierarchy, expressive but controlled composition |
| Agent workspace | Task and conversation continuity, clear states and approvals |

Color conveys meaning in combination with labels or icons, never alone. Check contrast in both themes, including hover, focus, disabled and selected states. Avoid status color collisions with brand accent. Prefer a coherent spacing scale and intentional radius family. Align edges and baseline; use cards only when grouping is meaningful.
