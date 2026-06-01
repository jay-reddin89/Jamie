## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2026-06-01 - Semantic Collapsibles and Dynamic Constraints
**Learning:** Using semantic `<button>` elements for collapsible headers is essential for keyboard/screen reader accessibility, but requires CSS resets to avoid browser-default button styles. Dynamic `max` attributes on date inputs provide immediate client-side validation that prevents logical errors like future birthdates.
**Action:** Always refactor generic interactive `div` containers to semantic elements like `<button>` or `<a>` and use standard ARIA patterns (`aria-expanded`, `aria-controls`) for state-driven UI components.
