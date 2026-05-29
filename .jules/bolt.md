## 2024-05-29 - Native Lazy Loading for Static Assets
**Learning:** This static application uses several very heavy unoptimized images (up to 2.1MB), which delay the Largest Contentful Paint (LCP) and block rendering.
**Action:** Always add native `loading="lazy"` attribute to below-the-fold images in static repositories to improve page load speed without adding third-party dependencies, explicitly excluding above-the-fold elements like logos to prevent anti-patterns.
