## 2024-06-02 - Image Optimization Architecture Anti-pattern
**Learning:** Native `loading="lazy"` functionality is not automatically applied in static unbundled architectures. For large below-the-fold image assets blocking the main thread, native lazy-loading needs to be explicitly injected avoiding critical above-the-fold assets.
**Action:** Always scan for unoptimized imagery that can delay LCP in purely static HTML setups and systematically add `loading="lazy"` to `<img>` tags below the fold.
