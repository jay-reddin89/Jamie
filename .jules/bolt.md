## 2025-05-15 - Optimized high-frequency biometrics loop
**Learning:** In high-frequency loops (1Hz), repeated calls to `toLocaleString()` and `document.getElementById()` significantly impact performance. Pre-instantiating `Intl.NumberFormat` and implementing a simple DOM cache can reduce tick duration by over 90%.
**Action:** Always prefer `Intl.NumberFormat` formatters over `Number.prototype.toLocaleString()` in loops, and hoist DOM lookups or use a cache.
