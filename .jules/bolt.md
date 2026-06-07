## 2025-05-15 - High-Frequency Update Loop Optimization
**Learning:** For logic running more frequently than once every few seconds (e.g., live timers), `document.getElementById` and redundant `Date` object allocations within the interval can significantly increase tick duration. Using a lazy `domCache` and dirty checking for `textContent` updates can reduce execution time by an order of magnitude.
**Action:** Always implement `domCache` and dirty checking for high-frequency biometric/timer loops. Hoist formatters and constants to avoid repeated work.
