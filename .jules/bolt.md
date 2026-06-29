## 2026-06-29 - High-Frequency Loop Optimization
**Learning:** In high-frequency loops (1Hz+), pre-instantiating `Intl.NumberFormat` instances and using a DOM cache can reduce tick duration by ~75%. Checking `el.textContent != val` before updating also prevents unnecessary DOM thrashing.
**Action:** Always hoist formatting logic and DOM lookups out of frequent intervals.
