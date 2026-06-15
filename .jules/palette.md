## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-16 - Semantic Collapsible Headers for A11y
**Learning:** Using `<div>` for collapsible headers breaks keyboard accessibility and screen reader navigation. Converting them to `<button type="button">` with `aria-expanded` and `aria-controls` provides a native, accessible experience.
**Action:** Always use `<button>` elements for interactive headers and ensure clear `:focus-visible` styles are defined, as default button styles can conflict with custom dashboard layouts.
