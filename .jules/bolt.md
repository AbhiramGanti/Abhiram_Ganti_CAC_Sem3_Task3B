## 2024-06-12 - Missing lazy loading for heavy images below the fold
**Learning:** The project uses a static, unbundled architecture with heavy image assets (up to 2.1MB). Without lazy loading, these images are downloaded immediately on initial load, which can block the main thread and severely delay LCP.
**Action:** Implement `loading="lazy"` on all below-the-fold images to optimize performance and prevent them from delaying the initial page render. Above-the-fold images (like the logo) should remain eager.
