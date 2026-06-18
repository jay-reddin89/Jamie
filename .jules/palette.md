## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-22 - Semantic Collapsible Headers
**Learning:** Using `div` for collapsible headers prevents keyboard accessibility and fails to communicate state to screen readers. Semantic `button` elements with `aria-expanded` and `aria-controls` provide a robust, accessible experience. When replacing `div`s that have horizontal margins with `button`s, using `width: calc(100% - margin_total)` ensures visual parity in dashboard layouts.
**Action:** Use semantic `button` elements for all interactive headers and synchronize ARIA attributes with the visibility state of controlled content.
