## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-16 - Accessible Collapsible Sections with ARIA
**Learning:** Using `div` elements for interactive toggles prevents keyboard navigation and screen reader recognition. Semantic `button` elements with `aria-expanded` and `aria-controls` attributes are essential for accessible disclosure patterns.
**Action:** Always use `<button>` for collapsible headers and synchronize `aria-expanded` state with the visibility of the controlled region.
