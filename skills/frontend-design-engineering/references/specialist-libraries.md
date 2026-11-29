# Specialist library routing

First check installed equivalents. Choose one justified library per need. Confirm maintenance, current API, runtime support and license; these are candidates, not guarantees.

| Task | Candidate |
|---|---|
| Toast feedback | [Sonner](https://sonner.emilkowal.ski/) or existing framework toast |
| Drawer / bottom sheet | [Base UI](https://base-ui.com/) where supported; [Vaul](https://vaul.emilkowal.ski/) for established compatible implementations (check maintenance before new use) |
| Command palette | [cmdk](https://cmdk.paco.me/) |
| OTP input | [input-otp](https://input-otp.rodz.dev/) |
| Dev/tuning controls | [Leva](https://github.com/pmndrs/leva) |
| Number transitions | [NumberFlow](https://number-flow.barvian.me/) |
| Animated text | [Torph](https://torph.lochie.me/) |
| Complex motion | [Motion](https://motion.dev/) |
| 3D globe | [Cobe](https://cobe.vercel.app/) |
| HTML/CSS to SVG | [Satori](https://github.com/vercel/satori) |
| Code highlighting | [Shiki](https://shiki.style/) |
| Dashboard charts | [Recharts](https://recharts.org/) |
| Streaming time-series | [Liveline](https://github.com/benjitaylor/liveline) |
| Drag & drop | [dnd kit](https://dndkit.com/) |
| Long lists | [Virtuoso](https://virtuoso.dev/) or [TanStack Virtual](https://tanstack.com/virtual) |
| Table state / sorting | [TanStack Table](https://tanstack.com/table) |
| Server state and caching | [TanStack Query](https://tanstack.com/query) |
| Form state | Existing form library, [TanStack Form](https://tanstack.com/form), or [React Hook Form](https://react-hook-form.com/) |
| Shared client state | [Zustand](https://zustand.docs.pmnd.rs/) |
| Conditional classes | [clsx](https://github.com/lukeed/clsx) |
| Typed variants | [CVA](https://cva.style/) |
| Theme switching | [next-themes](https://github.com/pacocoursey/next-themes) where compatible |
| Icons | [Lucide](https://lucide.dev/) or project's icon family |

Use CSS for ordinary hover/fade transitions, local state for local concerns, and semantic tables for modest datasets. Virtualization must preserve focus, keyboard access and meaningful screen-reader navigation. Charts need units, labels, truthful scales and an accessible alternative.
