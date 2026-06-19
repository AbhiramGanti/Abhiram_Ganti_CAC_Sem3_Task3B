## 2025-01-01 - Heavy Unoptimized Images in Static Repository
**Learning:** The repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay LCP. Native browser features like `loading="lazy"` must be manually applied to below-the-fold elements to optimize performance.
**Action:** When adding images in this unbundled architecture, manually implement `loading="lazy"` for all below-the-fold assets, while carefully excluding critical above-the-fold assets like primary logos to avoid performance anti-patterns.
