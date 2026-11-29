# Responsive, touch and content behavior

Use intrinsic grid/flex layout and existing breakpoints; choose breakpoints where content fails, not arbitrary device labels. Start from the narrowest supported layout. Check 320, 390, 768 and 1440 CSS px as representative sizes plus actual project targets.

## Local layout recipes

- Content shell: max-width for prose or marketing; fluid workspace for dense data; use consistent inline padding. Use min-width:0 on flex/grid children containing long text.
- Grid: use minmax(0,1fr) and sensible minimum sizes; avoid hardcoded desktop columns on mobile. Reorder only when DOM reading/focus order stays logical.
- Tables: intentional local horizontal scroll, sticky key columns if useful, column priority or detail view. Do not hide essential values without an alternate route.
- Sidebar: desktop persistent; mobile drawer or compact navigation with visible opener, accessible title and focus restoration. Preserve current location.
- Form: stack fields when width insufficient; inline groups only when related and readable; keep submit visible without covering content.
- Modal/sheet: constrained max-height, scrollable body, accessible close, safe-area padding, test virtual keyboard and long content.

Do not mask broken layout with global overflow-x:hidden. Fix overflow origin. Reserve media aspect ratios. Handle long URLs/emails using overflow-wrap where appropriate, and truncate only when full content remains accessible. Avoid fixed heights that clip translated text. Keep mobile zoom available. Use env(safe-area-inset-*) for edge-fixed UI when relevant. Test landscape, sticky elements and scroll containment. Use hover styles only when pointer supports hover; all essential actions work on touch and keyboard.

## Localization and RTL

Format dates and numbers with Intl APIs (or framework equivalent), using actual locale/time zone; never assume US formats. Keep units, decimals and currencies unambiguous. Allow longer translations and non-Latin scripts. Prefer logical CSS properties (margin-inline, padding-block, inset-inline-start). Mirror directional navigation and movement where appropriate, not logos or inherently directional data. Check mixed RTL/LTR identifiers, code and numeric columns. Use appropriate dir/lang and preserve accessible names. Test 200% zoom and large font settings where available.
