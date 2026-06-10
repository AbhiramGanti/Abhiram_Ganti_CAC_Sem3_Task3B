## 2024-05-18 - Lazy Loading Heavy Assets in Static Sites
**Learning:** In purely static, unbundled architectures with heavy image assets (up to 2.1MB), these assets block the main thread and severely delay LCP if native `loading="lazy"` is missing for below-the-fold elements.
**Action:** Always manually apply `loading="lazy"` to below-the-fold elements to optimize performance in static sites, taking care to explicitly exclude above-the-fold images (e.g., primary logos) to avoid the performance anti-pattern of lazy-loading critical assets.
