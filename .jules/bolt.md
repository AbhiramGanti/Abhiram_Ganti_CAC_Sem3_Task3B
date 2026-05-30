## 2024-05-30 - Native Image Lazy Loading Optimization

**Learning:** This repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay LCP (Largest Contentful Paint). Native browser features like `loading="lazy"` are required to optimize performance for below-the-fold assets, but it is important to exclude critical above-the-fold assets like logos to avoid performance anti-patterns.

**Action:** When working on pure HTML repositories, apply `loading="lazy"` native image loading selectively, ensuring it is only added to below-the-fold images and that critical visual elements are loaded eagerly.
