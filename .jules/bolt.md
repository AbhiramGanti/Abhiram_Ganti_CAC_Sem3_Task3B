## 2024-06-05 - Heavy Image Assets Block Main Thread
**Learning:** In a purely static, unbundled architecture with heavy image assets (up to 2.1MB), images easily block the main thread and delay the Largest Contentful Paint (LCP) if they are loaded eagerly without native browser attributes.
**Action:** Always implement `loading="lazy"` attributes on below-the-fold elements and avoid lazy-loading above-the-fold elements (e.g. primary logos) to optimize initial page render times in completely static environments.
