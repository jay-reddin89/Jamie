## 2025-05-15 - [DOM Cache Stale Reference]
**Learning:** Storing DOM elements in a global cache can lead to stale references if the parent container is re-rendered (e.g., via `innerHTML = ''`). This causes updates to target detached elements that are no longer visible.
**Action:** Scope DOM caches locally within the high-frequency update function or implement a mechanism to reset/clear the cache when the UI is re-rendered.
