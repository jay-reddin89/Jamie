## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-15 - Accessible Collapsible Sections
**Learning:** Converting `div`-based headers to semantic `button` elements requires a granular CSS reset (background: none, border: none, etc.) and explicit layout adjustments (like `width: calc(100% - 32px)`) to maintain visual consistency while gaining native keyboard and screen reader support.
**Action:** When implementing ARIA-enabled collapsible sections, use `<button>` for headers with `aria-expanded` and `aria-controls`, and ensure the content has `role="region"` and `aria-labelledby`.
