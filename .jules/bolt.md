## 2024-05-24 - Optimizing Purely Static Architectures with Heavy Assets
**Learning:** In purely static, unbundled architectures where heavy image assets (up to 2.1MB) block the main thread and delay LCP, there are no bundlers to automatically optimize or split code.
**Action:** Native browser features like `loading="lazy"` must be manually applied to below-the-fold elements (e.g., `<img>` and `<iframe>`) to optimize performance and unblock initial rendering.
