## 2025-05-15 - Optimized high-frequency biometric update loop
**Learning:** In high-frequency loops (1Hz+), utilizing pre-instantiated Intl.NumberFormat instances and implementing dirty checking on DOM textContent can reduce tick execution time by over 75%. Repeated .toLocaleString() calls and redundant document.getElementById lookups are major bottlenecks in vanilla JS dashboards.
**Action:** Always cache DOM references and pre-instantiate formatters outside of performance-critical intervals. Implement dirty checking to skip redundant DOM updates.
