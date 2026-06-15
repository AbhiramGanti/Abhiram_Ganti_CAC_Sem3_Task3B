## 2024-06-15 - Unoptimized Large Static Images Block Main Thread
**Learning:** This repository uses a purely static, unbundled architecture with heavy image assets (up to 2.1MB, like bannerimg.png) that block the main thread and delay LCP, reducing overall frontend performance.
**Action:** Always manually apply `loading="lazy"` native browser feature to below-the-fold image elements in static apps lacking build tools/bundlers to prevent resource contention and optimize rendering. Ensure above-the-fold images like logos are excluded.
