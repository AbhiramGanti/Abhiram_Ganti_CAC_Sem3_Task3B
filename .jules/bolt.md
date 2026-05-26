## 2024-05-26 - Static Site LCP Optimization
**Learning:** This repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay Largest Contentful Paint (LCP). Automated tools aren't present to optimize assets.
**Action:** Native browser features like `loading="lazy"` must be manually applied to below-the-fold elements to optimize performance and unblock critical path rendering.
