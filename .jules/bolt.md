## 2024-05-23 - Static Architecture Image Bottleneck
**Learning:** In purely static, unbundled architectures with heavy image assets (up to 2.1MB), images block the main thread and significantly delay LCP. Native browser features like `loading="lazy"` are not automatically handled by a bundler and must be manually applied.
**Action:** When working on static sites, explicitly verify and manually apply `loading="lazy"` to below-the-fold elements to prevent large media assets from degrading initial load performance.
