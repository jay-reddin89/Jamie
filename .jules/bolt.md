## 2024-05-20 - High-frequency live update loop optimization
**Learning:** In high-frequency loops (1Hz+), minimizing DOM lookups and pre-instantiating Intl.NumberFormat objects can reduce tick execution time significantly. Caching DOM elements in a state object and using loose inequality checks for text updates prevents redundant DOM manipulations.
**Action:** Use a `domCache` for frequent updates and instantiate formatters outside the update interval.
