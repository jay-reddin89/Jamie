## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2026-06-03 - Accessible Collapsible Sections
**Learning:** Using `div` for interactive headers obscures them from screen readers and keyboard users. Semantic `<button>` triggers with `aria-expanded` and `aria-controls` provide essential state feedback and native focus management.
**Action:** Implement collapsible sections using `<button>` elements and ensure visual styles (like focus indicators) are preserved through explicit CSS.
