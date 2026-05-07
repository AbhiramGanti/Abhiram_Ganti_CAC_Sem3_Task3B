## 2026-05-07 - Native Lazy Loading and Preconnect
**Learning:** For simple static sites with many images below the fold, using native `loading="lazy"` on `<img>` and `<iframe>` combined with moving `@import` CSS font loads to `<link rel="preconnect">` in HTML provides immediate render-blocking relief and saves significant initial bandwidth without complex JS refactors.
**Action:** Always check for native `loading="lazy"` opportunities and `@import` usage for fonts in simple static web projects as low-hanging, safe performance fruits.
