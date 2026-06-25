## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-16 - Accessible Collapsible Components
**Learning:** Converting `div`-based collapsible headers to semantic `<button>` elements significantly improves keyboard and screen reader accessibility. When doing so, a granular CSS reset (background: none, border: none, padding: 0, text-align: left, font-family: inherit) is required to maintain visual parity with the original `div` styling while gaining native focus management and interactive roles.
**Action:** Use buttons for all interactive components and synchronize `aria-expanded` and `aria-controls` using a unique counter to ensure consistent ARIA state across programmatically generated UI.
