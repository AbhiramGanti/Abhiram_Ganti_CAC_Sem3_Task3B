## 2024-06-04 - Static repository performance and image lazy loading
**Learning:** Native browser features like `loading="lazy"` must be manually applied to below-the-fold image elements to optimize performance in this purely static, unbundled architecture, which utilizes heavy image assets that block the main thread and delay LCP.
**Action:** When working with similar unbundled static repositories, explicitly check for and implement lazy loading on large below-the-fold assets, ensuring above-the-fold assets (like primary logos) are excluded to avoid performance anti-patterns.
