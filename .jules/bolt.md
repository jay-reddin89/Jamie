## 2025-05-14 - Optimized high-frequency biometric update loop
**Learning:** The `startLiveUpdates` function was performing redundant DOM lookups, Date object allocations, and expensive string formatting (like `toLocaleDateString`) during every 1-second tick. In a dashboard with many live counters, this can lead to unnecessary main-thread activity and battery drain on mobile devices.
**Action:** Implement lazy DOM caching, hoist Intl.NumberFormat and Intl.DateTimeFormat instances, and pre-calculate static values (like the parsed DOB and born-day string) outside the interval closure.
