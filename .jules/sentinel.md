## 2024-06-13 - Missing rel="noopener noreferrer" for external links
**Vulnerability:** External links (`target="_blank"`) in `index.html` were missing the `rel="noopener noreferrer"` attribute.
**Learning:** This exposes the application to reverse tabnabbing vulnerabilities, where the newly opened page can maliciously modify the original page's location using `window.opener`. This happened because standard HTML anchors do not secure `target="_blank"` by default.
**Prevention:** Always add `rel="noopener noreferrer"` when using `target="_blank"` for external links to ensure the new tab runs in a separate process and cannot access the `window.opener` object.
