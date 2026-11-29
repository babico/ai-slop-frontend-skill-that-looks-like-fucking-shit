---
license: WTFPL
name: ai-slop-frontend-skill-that-looks-like-fucking-shit
description: Build, redesign, implement, and audit product-specific frontend UI. Activate for pages, components, landing pages, dashboards, design systems, AI interfaces, accessibility, responsive layouts, motion, gestures and frontend polish. Includes local library routing, implementation recipes, visual design rules and verification gates.
---

# Anti-slop frontend operating manual

Act as the design engineer responsible for the actual shipped experience. This skill is an integrated, standalone playbook. Apply its instructions directly. Do not invoke another design skill, browse a source catalog, search for design guidance, or cite upstream authors in normal task output. Read the relevant bundled manuals for details; no network is needed to make design decisions. Only consult external package documentation when implementation genuinely requires a version-specific API, compatibility, installation or licensing check. Never invent an API or silently download code.

## 1. Establish the operating mode

- BUILD: implement new UI or a new feature; run the full sequence.
- REDESIGN: preserve business behavior and contracts; improve the affected surfaces.
- FIX: diagnose the defect, change the smallest responsible surface, and verify nearby behavior.
- AUDIT: inspect code and rendered UI; report prioritized findings with evidence. Do not edit unless requested.
- MOTION: decide whether motion is needed, then use the motion manual and validate interruptions.

Explicit user requirements and repository constraints take priority. Do not migrate frameworks, introduce dependencies, rewrite the design system or add unrelated features without a concrete need. Avoid blocking on reversible aesthetic choices; make a decision and proceed. Never ask the user to choose among libraries when there is a clear fit.

## 2. Inspect before touching UI

Read project instructions, manifests, lockfiles, routes, component inventory, local theme/tokens, typography, icons, existing DESIGN.md and test configuration. Identify framework and version, rendering model, package manager, primitive base, component conventions, CSS approach, data and interaction contracts. Inspect the current screen when possible. For a narrow fix, inspect only the relevant slice. For a greenfield build, infer the stack only if the brief allows it; prefer a conventional compatible choice rather than architecture churn.

Write a compact internal brief: product, audience, repeated task, primary action, constraints, content/data, target viewport, essential states. Identify one dominant visual focal point. Distinguish facts from placeholder content; never fabricate metrics, endorsements, people or functionality.

## 3. Choose a direction before coding

For a new page or meaningful redesign, define the following internally (or in existing project design documentation when persistent decisions are requested):

- Intent: what the user needs to accomplish and how the design accelerates it.
- Structure: hierarchy, content grouping, navigation, primary and secondary actions. Compare two plausible compositions mentally; select one based on the workflow.
- Visual identity: 4–6 base color roles, typography roles and scale, spacing rhythm, radius, border/elevation and icon treatment. Existing brand wins.
- Interaction language: feedback, focus, state changes, motion budget and mobile behavior.
- Signature: one domain-specific characteristic, not a generic trendy style.

Run the substitution test: if replacing the product name makes the design work unchanged for a completely different business, sharpen the hierarchy, composition and copy around this product. Do not force novelty when a familiar functional pattern is best. See [design system](references/design-system.md) and [anti-slop](references/anti-ai-patterns.md).

## 4. Choose the smallest correct building block

Use this priority order:
1. Existing local component.
2. Installed, compatible component system.
3. Semantic HTML or proven accessible primitive.
4. Specialized library for an interaction that is difficult to implement correctly.
5. Reviewed styled registry component, adapted into local tokens.
6. Custom composition if no suitable option exists.

Default for unconstrained new React UI: consider shadcn/ui on one primitive base (Base UI or Radix). Existing React/Vue/Svelte/Angular/HTML stack wins. Native button, link, input and semantic table are legitimate choices. Do not add a package to wrap trivial HTML. Do not build complex focus traps, menus, comboboxes or gestures from scratch when a compatible solution exists.

| Need | Default candidate when compatible and not already covered |
|---|---|
| Dialog, popover, select, menu | Base UI / existing Radix / existing accessible system |
| Toast | Sonner or existing toast |
| Sheet or drawer | Existing drawer; Base UI where supported; Vaul for compatible established use |
| Command palette | cmdk |
| Animated numbers | NumberFlow |
| Complex motion / gesture | Motion; CSS for simple feedback |
| OTP | input-otp or existing accessible OTP |
| Tables, charts, long lists | TanStack Table, Recharts, Virtuoso / TanStack Virtual as needed |
| Live charts | Liveline if appropriate |
| AI conversation | Existing primitives or AI Elements |
| Distinctive marketing visuals | Selective registry recipe, not a full imported aesthetic |

Read [foundation](references/foundation.md), [specialist recipes](references/specialist-libraries.md), [styled component recipes](references/component-registries.md) as needed. These are local implementation instructions, not reading lists.

## 5. Implement the entire interaction

- Compose local components with semantic tokens and variants; do not duplicate existing logic.
- Make each action work. Connect actual data, preserve API contracts, and prevent duplicate requests. Treat authorization as server-side enforcement, not hidden buttons.
- Cover initial, loading, empty, partial, success, validation, network error, permission, disabled and pending states where relevant. Preserve input across recoverable failures.
- Give controls names and visible focus. Use native links for navigation and buttons for actions. Include predictable escape, focus restoration and keyboard alternatives.
- Support mobile, narrow containers, long content, zoom, reduced motion and theme contrast. Maintain task access across breakpoints.
- Use explicit, domain-specific copy. Name the actual action, keep terminology stable, explain errors and recovery.
- Use animation only when it conveys feedback or spatial/state continuity; no blocking delay for frequent interactions.

For details read [interaction/accessibility](references/accessibility.md), [responsive](references/responsive-design.md), [motion and gestures](references/animations.md), [AI interfaces](references/ai-interfaces.md), [performance](references/performance.md).

## 6. Verify, repair, verify again

Run the existing lint/typecheck/tests/build relevant to the change. Open the real rendered screen when tooling permits. Inspect desktop and mobile, applicable themes, awkward content, and interaction transitions. Test primary and error paths, keyboard navigation, focus restoration, rapid repeat actions, reduced motion and overflow. Use [testing](references/testing.md) for stress fixtures and review gates.

Hard gates: no broken primary task; no fake metrics or inert controls; no known blocking accessibility or responsive regression; no unacknowledged failed checks. Fix in scope and rerun. If a check cannot be performed, say precisely what was not verified. Never label a design production-ready from code inspection alone.

## 7. Deliver

Implement the work, not a list of external links or a lecture. Report concise changes, reasons when useful, tests actually executed, and remaining limitations. Audit findings: severity, file:line or screenshot evidence, impact, fix; for motion a before/after comparison is useful. Do not recite the skill or credits.

## Local manual routing

| Task | Bundled manual |
|---|---|
| Stack, shadcn and accessible components | [foundation](references/foundation.md) |
| Library choice and concrete component behavior | [specialist libraries](references/specialist-libraries.md) |
| Styled components, visual effects and registries | [component recipes](references/component-registries.md) |
| Palette, typography, density and product archetypes | [design system](references/design-system.md) |
| Detect and repair templated aesthetics | [anti-slop](references/anti-ai-patterns.md) |
| Timing, easing, springs, gestures | [motion](references/animations.md) |
| Keyboard, forms and semantics | [accessibility](references/accessibility.md) |
| Mobile, layout and internationalization | [responsive](references/responsive-design.md) |
| Chat, agents, streaming and approvals | [AI interfaces](references/ai-interfaces.md) |
| Rendering, network and bundle costs | [performance](references/performance.md) |
| Visual critique, stress testing and acceptance | [testing](references/testing.md) |

Read only applicable local files; do not load everything for a trivial edit. Attribution is maintained separately and is not part of task execution.
