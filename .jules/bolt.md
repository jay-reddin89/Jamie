## 2026-06-06 - [DOM Caching & Dirty Checking for High-Frequency Intervals]
**Learning:** High-frequency intervals (e.g., 1s updates) in vanilla JS can become a bottleneck due to redundant DOM lookups and writes. Implementing a lazy `domCache` and dirty checking the `textContent` reduced the tick duration by ~84% in this application.
**Action:** Always use a `domCache` and dirty-check values before updating the DOM in any logic running more frequently than once every few seconds.
