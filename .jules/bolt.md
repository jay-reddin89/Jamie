## 2026-06-18 - [High-Frequency Loop Optimization]
**Learning:** In high-frequency loops (1Hz+), utilizing pre-instantiated Intl.NumberFormat instances is significantly more performant than repeated calls to Number.prototype.toLocaleString(). DOM caching and dirty checking further reduce overhead by avoiding redundant element lookups and property writes.
**Action:** Always hoist Intl formatters, time constants, and DOM references outside of setInterval or requestAnimationFrame loops. Implement basic dirty checking before updating textContent.
