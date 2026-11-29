# Accessibility

Target [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/) unless project requirements specify otherwise. Consult [ARIA APG](https://www.w3.org/WAI/ARIA/apg/) for complex patterns.

- Native semantics before ARIA. Every control has an accessible name; labels and errors are associated with inputs.
- All critical tasks keyboard-operable, with visible focus, logical order, no traps outside intentional modal behavior, escape/dismiss and focus restoration.
- Text contrast: 4.5:1 normal, 3:1 large; relevant non-text UI contrast 3:1. Apply WCAG exceptions correctly. Never encode meaning solely by color.
- Support reflow at 320 CSS px where applicable, text zoom, reduced motion, accessible status messaging, and meaningful alternative text.
- WCAG 2.2 AA target size minimum is generally 24 by 24 CSS px subject to exceptions; prefer larger touch targets where space permits.
- Dialogs need accessible labels; tooltips cannot be the sole source of important information. Tables use headers and captions as appropriate. Charts offer textual data or equivalent descriptions.
- Run automated checks where available and manually test keyboard and representative assistive technology when possible. Record gaps; automated scans are not conformance certification.
