## 2024-05-14 - Static Architecture Missing Lazy Loading
**Learning:** This repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and delay LCP. Native browser features like `loading="lazy"` are not automatically applied and must be manually applied to below-the-fold elements to optimize performance.
**Action:** When working on similar static unbundled sites, check for heavy unoptimized images and apply `loading="lazy"` to below-the-fold images to optimize LCP and save bandwidth.
