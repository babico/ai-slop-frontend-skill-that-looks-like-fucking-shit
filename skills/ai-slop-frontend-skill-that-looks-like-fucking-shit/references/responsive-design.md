# Responsive design

Design around available space and task priority, not device names. Use CSS grid/flex, intrinsic sizing, container queries where supported and breakpoints from the existing system. Validate 320, 390, 768 and 1440 CSS px or the project's supported widths.

Keep important actions reachable on touch, keyboard and pointer. Do not hide indispensable data without an alternate route. Dense tables may use intentional horizontal scrolling, column priority or accessible detail views; avoid entire page overflow. Test long words, translated strings, large numbers, 200% text zoom, empty content and real-length labels. Use safe-area insets for fixed mobile actions where relevant.

Check sticky headers and footers, virtual keyboards, modal sizing, viewport units, focus not obscured by overlays, image aspect ratios, hover alternatives and orientation. Avoid duplicating DOM with conflicting accessible names. Responsive transformations should preserve meaning and action order.
