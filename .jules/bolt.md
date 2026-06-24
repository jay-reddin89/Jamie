## 2025-05-15 - High-frequency Loop Optimization
**Learning:** In 1Hz update loops, the overhead of document.getElementById, new Date() allocation, and Intl.NumberFormat instantiation dominates execution time.
**Action:** Implement state-level DOM caching, hoist Date objects, and pre-instantiate number formatters to achieve >90% reduction in tick duration.
