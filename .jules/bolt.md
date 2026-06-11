## 2025-05-14 - [High-Frequency UI Update Optimization]
**Learning:** High-frequency `setInterval` loops (1s or faster) in this codebase often perform redundant DOM lookups, expensive string formatting (like `toLocaleString`), and unnecessary object allocations inside the interval closure.
**Action:** Use a lazy `domCache`, hoist `Intl.NumberFormat` instances, pre-calculate static strings (like birth day of week), and implement dirty checking to skip DOM updates if the value hasn't changed.
