## 2024-06-15 - [Apply Native Lazy Loading to Below-the-fold Images in Static Unbundled Architecture]
**Learning:** The repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay LCP. Native browser features like `loading="lazy"` must be manually applied to below-the-fold elements to optimize performance.
**Action:** Always verify if an app has a bundler. If not, manually inject `loading="lazy"` to offscreen images, taking care to ignore above-the-fold critical assets like primary logos.
