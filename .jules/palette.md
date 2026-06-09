## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-20 - Semantic Collapsible Sections
**Learning:** Using `div` for interactive collapsible headers breaks keyboard navigation and screen reader support. Converting them to `button` elements with `aria-expanded` and `aria-controls` (using unique IDs) restores accessibility.
**Action:** Always use semantic `<button>` for collapsible headers and link them to their content via ARIA attributes.
