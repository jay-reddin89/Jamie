## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-15 - Enhancing Collapsible Section Accessibility
**Learning:** Converting static `div` toggles to semantic `<button>` elements with `aria-expanded` and `aria-controls` is essential for keyboard and screen reader accessibility. High-frequency dashboards often overlook basic semantic structure in favor of visual state management.
**Action:** Use semantic `<button>` elements for all interactive toggles and ensure ARIA attributes are programmatically synchronized with the visual state.
