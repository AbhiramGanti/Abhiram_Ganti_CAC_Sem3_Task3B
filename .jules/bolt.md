## 2024-06-16 - Static Architecture LCP Bottleneck
**Learning:** This repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB) that block the main thread and significantly delay Largest Contentful Paint (LCP) because there are no built-in bundler optimizations.
**Action:** Native browser features like `loading="lazy"` must be manually applied to below-the-fold image elements, explicitly excluding above-the-fold elements (like primary logos) to avoid the performance anti-pattern of lazy-loading critical assets.
