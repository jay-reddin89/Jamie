## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-15 - Accessible Collapsible Sections
**Learning:** Pairing a `<button>` header with a content container using `role="region"` and `aria-labelledby` provides optimal screen reader support. Using a global counter for unique ID generation ensures reliable ARIA attribute synchronization in programmatically generated components.
**Action:** Always use semantic buttons for interactive headers and implement robust ID synchronization for ARIA relationships between controls and their target regions.
