## 2025-05-15 - Improving Onboarding Accessibility and Feedback
**Learning:** Global `:focus-visible` styles on universal selectors are easily suppressed by components using `outline: none`. Proper label association via `for` attributes is critical for mobile tap targets and screen readers.
**Action:** Always check for `outline: none` in existing CSS when implementing global focus indicators and ensure `for`/`id` pairs are strictly matched across the form.

## 2025-05-24 - Semantic Collapsible Headers for Accessibility
**Learning:** Collapsible section headers must be implemented as `<button type="button">` to avoid accidental form submissions (e.g., within the onboarding form) and ensure semantic accessibility for screen readers. ARIA attributes (`aria-expanded`, `aria-controls`) provide critical state information to assistive technologies.
**Action:** When creating interactive elements that toggle content, use semantic buttons and synchronize ARIA state with the DOM visibility.
