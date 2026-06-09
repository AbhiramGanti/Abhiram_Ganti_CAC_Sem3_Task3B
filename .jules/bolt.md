## 2025-06-08 - Unbundled Heavy Images in Static HTML Architecture
**Learning:** This static repository relies heavily on unbundled, unoptimized image assets (up to 2.1MB each) which block the main thread and delay the Largest Contentful Paint (LCP) because there is no build step or framework to handle optimization automatically.
**Action:** Always manually apply the native `loading="lazy"` attribute to below-the-fold images in this codebase to defer offscreen image loading and improve performance. Ensure critical above-the-fold assets are excluded.
