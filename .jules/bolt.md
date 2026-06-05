## 2025-05-14 - [Dirty checking type mismatch]
**Learning:** When implementing dirty checking for DOM updates (e.g., `el.textContent !== val`), remember that `textContent` is always a string. If `val` is a number, the check will always be true (e.g., `30 !== "30"`), causing redundant DOM writes.
**Action:** Use `el.textContent !== String(val)` or `el.textContent != val` to ensure correct comparison.
