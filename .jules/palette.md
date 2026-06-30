## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-15 - Semantic Buttons for Collapsible Sections
**Learning:** Refactoring non-semantic `div` headers to `button` elements is essential for keyboard accessibility (TAB navigation) and screen readers. However, browser default button styles (padding, background, alignment) can break layouts if not carefully reset.
**Action:** When converting divs to buttons, use a granular CSS reset (background: none, border: none, padding: 0) and explicitly restore layout properties like margins that might have been applied via JS or inherited differently by buttons.
