# Performance

Measure before optimizing. Use existing bundle analysis, browser performance tools and realistic datasets. Avoid importing multiple animation or UI stacks for minor effects. Prefer tree-shakable imports, stable keys, lazy loading of expensive optional features and properly sized images. Keep server/client boundaries compatible with the framework; avoid unnecessary hydration and client fetching.

For large lists or tables measure rendering and memory before selecting virtualization. For high-frequency charts throttle/batch updates when appropriate and preserve data fidelity. Use responsive images, dimensions and font loading to limit layout shift. Avoid expensive continuous effects, especially on low-end mobile.

Use Core Web Vitals as reference targets (LCP <= 2.5s, INP <= 200ms, CLS <= 0.1 at the 75th percentile) where field measurements are available. Lab values are diagnostic, not proof of production outcomes. See [web.dev/vitals](https://web.dev/articles/vitals).
