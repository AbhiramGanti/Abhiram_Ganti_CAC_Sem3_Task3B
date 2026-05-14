## 2024-05-24 - Native lazy loading for static HTML
**Learning:** When dealing with static HTML that has heavy off-screen image and iframe content, using the native `loading="lazy"` attribute is a very safe, simple, and effective performance win that avoids JS complexity.
**Action:** Always check for off-screen `<img/>` and `<iframe>` tags in static or dynamic HTML pages, and apply `loading="lazy"` where appropriate to defer network requests and lower initial load time.
