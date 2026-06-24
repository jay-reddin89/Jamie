## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-24 - Semantic Collapsible Headers for Screen Readers
**Learning:** Using `div` elements for interactive collapsible headers prevents keyboard navigation and lacks state communication for assistive technologies. Semantic `button` elements with `aria-expanded` and `aria-controls` provide a robust, accessible pattern that requires minimal CSS resets.
**Action:** Always use `<button type="button">` for interactive toggles and ensure `aria-expanded` state is programmatically synchronized with content visibility.
