# Bolt's Performance Journal

## 2026-06-08 - [Stale Closures & Calendar Accuracy]
**Learning:** Hoisting constant values like 'dob' (Date object) out of high-frequency update loops into a start function's closure is a great optimization, but care must be taken to clear previous intervals if the start function is re-called with new state. Also, simple millisecond-to-year division is insufficient for calendar-accurate age displays; full Date component logic must be preserved for "Years" counters.
**Action:** Always implement interval clearing (e.g., state.updateInterval) and prefer robust calendar logic for core biometric counters even when optimizing high-frequency paths.
