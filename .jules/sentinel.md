## 2024-06-29 - Reverse Tabnabbing via target="_blank"
**Vulnerability:** External links using `target="_blank"` without `rel="noopener noreferrer"`.
**Learning:** This is a common oversight where external sites can access the `window.opener` object to maliciously redirect the original tab or harvest referrer information.
**Prevention:** Always pair `target="_blank"` with `rel="noopener noreferrer"` for any anchor tags pointing to external URLs.