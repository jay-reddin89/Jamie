## 2025-01-24 - High-frequency update loop optimization
**Learning:** In the current implementation, `startLiveUpdates` runs every 1000ms but performs multiple `document.getElementById` calls, repeated `new Date()` object allocations, and redundant locale string formatting. These operations, while small individually, accumulate overhead in a dashboard intended for high-frequency updates or low-power devices.
**Action:** Implement DOM caching, hoist constants, use `Date.now()`, and pre-instantiate `Intl.NumberFormat` instances to minimize per-tick execution time.
