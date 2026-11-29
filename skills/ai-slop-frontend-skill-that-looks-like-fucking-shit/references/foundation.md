# Foundation: implementation rules

## Stack selection

Inspect package.json, lockfile, components.json, CSS entrypoints, aliases and existing imports. Detect Next.js server/client boundaries, Vite, Vue, Nuxt, Svelte, Angular, or native HTML before selecting components. Use the existing package manager. If an existing system (Mantine, MUI, Chakra, Ant Design, Headless UI, React Aria, Fluent, Carbon, Primer or another) solves the need, use it. Never import React into another framework solely to use this skill.

For greenfield React, shadcn is a useful source-owned layer with Base UI or Radix primitives. Base UI and Radix have different APIs: Base UI often uses a render prop, Radix often uses asChild. Inspect the installed base and local wrappers. Avoid mixed dialog/menu systems unless intentionally integrated. For ordinary content use native HTML semantics.

## shadcn workflow

- Inspect components.json and local component source; discover actual alias and CSS configuration.
- Use existing variants and components before registry installation. The package runner must match the lockfile.
- Typical CLI patterns: npx shadcn@latest info --json, npx shadcn@latest add dialog. Confirm installed CLI supports a command before running it. Review resulting files, dependencies and diffs; never overwrite customized files casually. Pin or use the repository's established dependency policy where applicable.
- Use semantic tokens (background, foreground, primary, muted, border, destructive), not random utility color values. Theme global tokens in the existing CSS entrypoint; adapt local component variants rather than piling on overrides.
- Prefer flex/grid gap to ad hoc margins; use a common size variant for controls, consistent icon treatment, and class merge helpers when already present. Do not set arbitrary overlay z-indices; manage portals and stacking coherently.

## Component selection and acceptance

| Need | Compose | Required behavior |
|---|---|---|
| Action | Button + optional icon + spinner | Native button, explicit type, disabled/pending policy |
| Modal | Dialog + title + description if useful + footer | Accessible name, trap, Escape, restore focus |
| Destructive confirmation | AlertDialog + cancel + explicit action | Explain consequence; safe initial focus where appropriate |
| Contextual menu | DropdownMenu + groups + items | Arrow navigation, typeahead where supported, Escape |
| Select | Native select or Select + groups + items | Label, keyboard, clear state; no pseudo-select div |
| Searchable options | Combobox + input + list | Active option, no-results, Escape, async race handling |
| Tabs | Tabs + list + triggers + panels | Correct tab/panel association, arrow keys, focus |
| Tooltip | Tooltip + trigger | Supplementary text only; focus and hover; escape |
| Side navigation | Sidebar or semantic nav + links | Current page indication, mobile access, real URLs |
| Card | Meaningful heading/content/actions | Use only if grouping has purpose; avoid nested card soup |
| Form | Form/Field + label + control + help/error | Invalid state associated with control; focus first error |
| Feedback | Alert, Empty, Skeleton, Progress, toast | Choose by persistence and urgency, not decoration |
| Data | Semantic Table, pagination, chart | Headers, units, empty/error, sort labels |
| Avatar | Image + fallback | Name or decorative semantics; handle failure |

Component names vary by framework and version; these are compositions, not guaranteed exports. Use installed APIs. For shadcn projects with Field, InputGroup, Empty, Skeleton, Separator or Alert wrappers, use them instead of visually inconsistent one-offs. For Base UI toast use the project's existing toast abstraction when present; for Radix/shadcn Sonner is often suitable. Never assume a second toast system is needed.

## Architecture rules

Keep presentational variants separate from data fetching and permission checks. Avoid global state for a single dialog. Keep form and route state where it belongs; persist useful filters in URL when shareable. Do not duplicate server state into unrelated stores. Client-only APIs need the correct rendering boundary. Preserve SSR/hydration consistency, local test patterns and import conventions.
