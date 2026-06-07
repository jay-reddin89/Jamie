## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-16 - Semantic Collapsible Sections
**Learning:** Using generic `div` elements for interactive collapsible headers prevents keyboard navigation and hides state from screen readers. Converting these to semantic `button` elements with `aria-expanded` and `aria-controls` provides a robust, accessible pattern for dashboard sections.
**Action:** Always use semantic `<button type="button">` for interactive headers and ensure appropriate ARIA attributes are used to communicate state. Use CSS resets to maintain visual design while enabling native focus and hover behaviors.
