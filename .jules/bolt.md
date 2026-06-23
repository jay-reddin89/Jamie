## 2025-05-14 - [High-Frequency Loop Optimization]
**Learning:** In high-frequency loops (1Hz+), repeated DOM lookups and `toLocaleString()` calls are significant bottlenecks. Pre-instantiating `Intl.NumberFormat` and implementing a simple DOM cache can reduce tick duration by over 90%.
**Action:** Always use pre-instantiated formatters and DOM caching for real-time tickers.

## 2025-05-14 - [Repository Hygiene]
**Learning:** This repository's `.gitignore` is minimal. Build artifacts like `dist/`, lock files like `pnpm-lock.yaml`, and local logs like `dev_server.log` are not ignored and must be manually cleaned before submission.
**Action:** Manually delete `dist/`, `pnpm-lock.yaml`, and `*.log` before calling `submit`.
