## 2025-05-14 - High-frequency DOM update optimization
**Learning:** In applications with high-frequency updates (e.g., live counters), redundant DOM lookups, `new Date()` allocations, and `toLocaleString()` calls can significantly impact performance, especially on low-powered devices. Using a local DOM cache, hoisting constants, and utilizing `Intl.NumberFormat` can reduce the execution time of a single update tick by over 90%.
**Action:** Always cache DOM elements, pre-instantiate formatters, and use `Date.now()` for real-time update loops.
