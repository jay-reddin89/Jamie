## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-22 - Semantic Buttons and Layout Consistency
**Learning:** Refactoring interactive `div` elements to semantic `<button>` elements is essential for accessibility but requires careful CSS resets (background, border, font-family) to avoid visual regressions. Hardcoded layout calculations like `width: calc(100% - 32px)` are fragile and can cause issues if the same component logic is reused in different layout contexts (e.g., standalone vs. main app).
**Action:** Scoped button resets should be used to maintain visual parity, and width calculations should be verified across all pages where the component is rendered.
