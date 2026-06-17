## 2024-06-18 - Native lazy loading optimization
**Learning:** This repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay LCP. Native browser features like `loading="lazy"` must be manually applied to below-the-fold elements to optimize performance.
**Action:** When working in static architectures with large image assets, always identify below-the-fold images and manually add the `loading="lazy"` attribute, while ensuring above-the-fold assets are excluded from this optimization to avoid anti-patterns.
