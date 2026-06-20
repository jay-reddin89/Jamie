## 2025-05-15 - [High-frequency loop optimization]
**Learning:** In a 1Hz update loop (like a live dashboard), `document.getElementById` and `Intl.NumberFormat` instantiation are significant bottlenecks. Caching DOM elements and reusing formatters can reduce tick execution time by over 90%.
**Action:** Always cache DOM lookups and hoist constant objects (like Dates and Formatters) outside of high-frequency intervals.
