## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-16 - Accessible Collapsible Patterns in Dynamic Dashboards
**Learning:** When refactoring `div`-based interactive headers into semantic `button` elements, a granular CSS reset (background: none, border: none, etc.) is required to maintain the original design. Using a global counter to generate unique IDs for `aria-controls` and `aria-labelledby` ensures robust screen reader support in programmatically generated UI components.
**Action:** Implement a `sectionCounter` for dynamic IDs and apply `width: calc(100% - margins)` to button headers to match the layout of the parent containers.
