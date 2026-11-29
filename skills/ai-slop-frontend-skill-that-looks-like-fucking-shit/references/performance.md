# Frontend performance

Measure before adding complexity. Preserve existing build and runtime architecture. Track actual bundle changes and primary interaction costs; do not promise improvements without measurement.

- CSS transitions over motion packages for trivial effects. Tree-shake imports, split expensive optional UI and defer offscreen visual effects.
- Prefer transform/opacity for motion; avoid repeated forced layout. Batch DOM reads/writes; no per-pointer React state update for drag. Profile expensive filters, shadows and canvas.
- Avoid unnecessary client hydration and duplicate fetches. Keep server data cache separate from UI state. Cancel stale queries, handle race conditions and avoid expensive controlled-input work per keystroke.
- Images: correct sizes, explicit dimensions/aspect ratio, responsive sources, below-fold lazy loading, prioritize actual LCP asset only. Use efficient formats where supported. Font subsets/weights, fallback metrics and appropriate font-display; preload only critical resources.
- Large lists: measure first; choose server pagination, virtualization, or content-visibility where appropriate. Keep stable keys and overscan; preserve focus and screen-reader access.
- Streaming charts/transcripts: batch updates, bound memory, avoid reprocessing unchanged content, preserve data fidelity. Offscreen decorative loops should stop.
- Avoid unnecessary preconnects and third-party requests; protect user data and do not send private content to design services.

Reference thresholds for good Core Web Vitals at field p75: LCP <=2.5s, INP <=200ms, CLS <=0.1. Lab diagnostics do not prove real-user metrics. Test realistic device/network conditions if available, report measurement scope and regressions honestly.
