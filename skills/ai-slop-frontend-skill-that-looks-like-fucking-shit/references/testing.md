# Verification gates

## Before completion

1. Run applicable project lint, typecheck, unit tests and build using the existing package manager. Do not invent commands or ignore failures.
2. Start the documented app if possible. Capture and inspect actual renders at representative desktop and mobile sizes, in relevant light/dark themes.
3. Exercise the primary workflow with realistic data. Test loading, empty, error, disabled, long-content and permission states where applicable.
4. Test keyboard Tab/Shift+Tab, Enter/Space, Escape and focus restoration for overlays; check reduced motion and mobile overflow.
5. Run [Playwright](https://playwright.dev/) or the project's browser tests; add focused regression tests where justified. Use [axe-core](https://github.com/dequelabs/axe-core) if already available or approved.
6. Inspect console and network errors relevant to the changed flow. Check dependency diff and license obligations.
7. Fix regressions and re-run relevant checks. Do not report success for checks that were skipped or failed.

When browser access or runtime is unavailable, do the static checks that are possible and explicitly list what remains unverified. Do not claim screenshot review based on code alone.

## Audit-only requests

Return findings ordered by impact with component/file, evidence, user impact, and a specific fix. Distinguish observed defects from hypotheses. Do not modify code unless requested.
