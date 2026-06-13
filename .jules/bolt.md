## 2024-06-13 - Static Image-Heavy Architecture LCP Bottleneck
**Learning:** This static, unbundled repository relies heavily on large image assets (up to 2.1MB) that block the main thread and delay LCP, as there is no modern bundler (like Webpack or Vite) optimizing these assets automatically.
**Action:** Always manually apply native browser optimizations like `loading="lazy"` to below-the-fold elements and ensure they are explicitly tracked via Bolt inline comments when working in such architectures.
