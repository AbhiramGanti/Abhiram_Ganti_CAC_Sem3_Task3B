## 2024-06-08 - Added Lazy Loading to Below-the-fold Images
**Learning:** Native browser features like `loading="lazy"` must be manually applied to below-the-fold elements in static unbundled architectures with heavy image assets to optimize performance and prevent blocking the main thread.
**Action:** Always check for and apply `loading="lazy"` to images that appear below the fold.
