## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-16 - Semantic Buttons for Collapsible Content
**Learning:** Refactoring `div` based toggles to `<button>` elements provides native keyboard support and better screen reader context via `aria-expanded` and `aria-controls`. When resetting button styles, `!important` may be necessary to preserve themed background gradients from more specific selectors.
**Action:** Use `<button type="button">` for all interactive triggers. Implement a unique ID system (e.g., `sectionCounter`) to synchronize `aria-controls` with the targeted content region.
