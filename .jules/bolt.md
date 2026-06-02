## 2025-05-15 - [High-Frequency Update Loop Optimization]
**Learning:** Significant performance gains in high-frequency update loops (e.g., 1Hz biometric counters) can be achieved by combining lazy DOM caching, dirty checking, and hoisting expensive operations (like `Intl.NumberFormat` instantiation or `new Date()` calculations) outside the loop.
**Action:** Always check for redundant DOM lookups and writes in `setInterval` or `requestAnimationFrame` callbacks. Use a `domCache` and verify `textContent` changes before writing.
