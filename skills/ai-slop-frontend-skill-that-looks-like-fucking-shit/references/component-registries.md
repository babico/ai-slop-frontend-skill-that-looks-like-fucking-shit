# Styled component and visual recipes

You do not need to visit a gallery to execute this manual. Choose a pattern here, implement with the existing primitives, and tailor it to the product. If a package or registry component is explicitly needed, inspect actual install payload, license and compatibility first. No automatic download or copying remote examples. Names are candidate ecosystems, not required external references.

| Need | Candidate ecosystem | Local design recipe |
|---|---|---|
| AI workflow | Beautiful UI, AI Elements | Quiet transcript, structured tool activity, approval surfaces, persistent composer |
| Interaction-rich control | BeUI | Small bounded popovers, clear active states, anchored entrance |
| Distinctive widget | Rare UI | One purposeful interactive moment, rest of UI neutral and predictable |
| Marketing hero | Magic UI, Aceternity, React Bits | One signature visual supported by headline and action; no effect stack |
| Application sections | Origin UI, shadcn | Form/table/sidebar composition, uniform controls, domain-specific layout |
| Micro-interaction | Transitions.dev | Short feedback tied to state; reversible, no layout jumps |
| Broad discovery | 21st.dev, Kokonut UI | Select one compatible pattern; adapt rather than paste an entire theme |

## Local compositions

**Hero with product proof:** use a single descriptive headline, a short concrete value statement, one primary action, optional secondary action and an actual product preview/demo or supplied imagery. For desktop, asymmetry can focus the preview; mobile should follow natural reading order. Reserve space for media. Avoid fake testimonials, generic metrics and irrelevant floating tags.

**Feature section:** organize around user problems or a sequence, not automatically three equal cards. Use an annotated product detail, editorial columns, a comparison table or ordered steps if the content calls for it. One strong visual is enough.

**Dashboard:** narrow workspace nav, action bar, primary data surface and contextual detail. KPI strip only when values guide decisions. Align numbers; use status words with color. Prefer flat separators over many bordered cards. Preserve table access on small screens.

**Settings:** group related fields by user intent. Use clear labels/help, inline validation and explicit save or transparent autosave. Place destructive actions apart. Warn about unsaved edits if navigation loses work.

**Interactive background:** decorative and pointer-events:none; low contrast behind text, static or off under reduced motion, never steals scroll or keyboard focus. Use CSS gradients/texture only when they support identity. Do not add a GPU-heavy dependency for a subtle effect.

**Dynamic visual or 3D:** ensure useful fallback without WebGL, lazy loading, bounded animation and visible purpose. Keep critical content outside canvas. Do not add a 3D card to an operations table.

## Integration contract

Compare candidates by interaction correctness, accessibility, existing stack, dependency count, visual fit and maintenance. Replace demo tokens, spacing, copy, icon set, shadows and radius. Strip unrelated animations. Review generated files, dependency changes and license obligations. Preserve source attribution required by licenses. If a compatible installed primitive is enough, do not import a registry component at all.
