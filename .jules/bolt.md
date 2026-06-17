## 2025-01-24 - Initial Performance Audit
**Learning:** The `startLiveUpdates` function in `script.js` (and `combi.html`) runs every second and performs multiple redundant operations: re-creating Date objects, querying the DOM by ID 13 times, and using expensive `.toLocaleString()` calls. While 1Hz is not extremely high frequency, these inefficiencies accumulate, especially if the frequency is increased for a "smoother" live feel.
**Action:** Implement DOM caching, hoist Date constants, use `Intl.NumberFormat` for performance, and apply dirty checking to minimize DOM thrashing.
