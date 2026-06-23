## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-22 - Semantic Collapsible Sections
**Learning:** Using `div` elements for interactive collapsible headers prevents keyboard navigation and doesn't communicate state to screen readers. Implementing them as `<button>` elements with `aria-expanded` and `aria-controls` provides native accessibility.
**Action:** Always use `<button>` for interactive elements and synchronize state with appropriate ARIA attributes and unique IDs.
