# Foundation selection

## Decision order

1. Existing local components and design tokens.
2. Existing framework-native or installed component system.
3. A compatible headless primitive or native HTML.
4. A reviewed registry component adapted to local styling.
5. Custom code where the product genuinely requires it.

For a new React application with no constraints, consider shadcn/ui with one supported primitive base; Base UI is a strong candidate and Radix is a proven alternative. Do not mix primitive systems indiscriminately. Inspect installed versions and component APIs; Base UI render and Radix asChild conventions are not interchangeable. For plain HTML, prefer native buttons, inputs, details and dialogs where appropriate.

| Resource | Use |
|---|---|
| [shadcn/ui](https://ui.shadcn.com/) | Source-owned styled components and registries |
| [Base UI](https://base-ui.com/) | Headless accessible React primitives |
| [Radix](https://www.radix-ui.com/) | Headless React primitives |
| [React Aria](https://react-spectrum.adobe.com/react-aria/) | Accessible behavior for complex React interactions |
| [MUI](https://mui.com/), [Mantine](https://mantine.dev/), [Ant Design](https://ant.design/), [Chakra](https://chakra-ui.com/) | Existing full React systems |
| [Headless UI](https://headlessui.com/) | Existing supported React/Vue projects |
| [Fluent UI](https://react.fluentui.dev/), [Carbon](https://carbondesignsystem.com/), [Primer](https://primer.style/) | Product/platform-specific systems |

For shadcn, inspect components.json and installed files. Read [CLI docs](https://ui.shadcn.com/docs/cli). Use the project's runner; example: npx shadcn@latest add dialog. Review generated files, lockfile and registry metadata before accepting changes. Never overwrite customized components without explicit need. Use semantic tokens and built-in variants, and compose rather than duplicate.

Frameworks other than React: preserve the stack and select compatible local equivalents. Do not import React components into Vue, Svelte, Angular or server-only HTML merely because the catalog lists them.
