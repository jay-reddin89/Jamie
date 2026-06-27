## 2025-05-20 - [Initial Profiling]
**Learning:** The `startLiveUpdates` high-frequency loop (1Hz) is inefficient due to multiple `new Date()` allocations, repeated DOM lookups, and expensive `toLocaleString()` calls on every tick. It also leaks intervals if `renderResults` is called multiple times.
**Action:** Implement DOM caching, hoist date constants, use `Date.now()`, pre-instantiate `Intl.NumberFormat` formatters, and ensure intervals are cleared before restart.
