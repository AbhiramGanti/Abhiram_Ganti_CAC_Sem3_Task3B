## 2024-06-11 - Static Architecture Requires Manual Lazy Loading
**Learning:** In a static HTML architecture without modern bundling or dynamic loading capabilities, heavy below-the-fold image assets (like 2.1MB images) delay the Largest Contentful Paint (LCP) significantly because they block the main thread.
**Action:** Always manually inject `loading="lazy"` attributes into below-the-fold `<img>` tags in purely static architectures to leverage native browser optimizations, while explicitly excluding critical above-the-fold assets like primary logos.
