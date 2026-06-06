## 2024-06-07 - Unbundled static architecture and lazy loading
**Learning:** This codebase uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay LCP.
**Action:** Always manually apply native browser features like `loading="lazy"` to below-the-fold elements to optimize performance, but explicitly exclude above-the-fold assets (e.g., primary logos) to avoid the performance anti-pattern of lazy-loading critical assets.
