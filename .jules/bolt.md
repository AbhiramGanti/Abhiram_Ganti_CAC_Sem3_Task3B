## 2024-06-02 - Heavy Image Assets in Static Architecture
**Learning:** The repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay LCP.
**Action:** Manually apply native browser features like `loading="lazy"` to below-the-fold elements to optimize performance, taking care to exclude above-the-fold assets like logos.
