## 2024-05-24 - Synchronous High-Res Image Loading Anti-Pattern
**Learning:** This specific single-page architecture loads multiple high-resolution local images and an iframe synchronously, creating a main-thread bottleneck.
**Action:** Always apply native `loading="lazy"` attributes to all below-the-fold `<img>` and `<iframe>` assets in static one-pagers to defer loading.
