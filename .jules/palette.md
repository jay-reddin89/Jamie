## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-16 - Semantic Collapsible Sections for Screen Readers
**Learning:** Using `div` elements for interactive headers prevents keyboard navigation and lacks semantic meaning for assistive technologies. Implementing `<button type="button">` with `aria-expanded` and `aria-controls` coupled with a `role="region"` content container provides a standard, accessible experience.
**Action:** Always use `<button>` for interactive headers and link them to their content regions via ARIA attributes and unique IDs.
