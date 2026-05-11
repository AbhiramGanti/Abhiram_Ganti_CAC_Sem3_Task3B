## 2024-05-18 - Target Blank Vulnerability
**Vulnerability:** Reverse tabnabbing vulnerability where `target="_blank"` was used without `rel="noopener noreferrer"`.
**Learning:** `index.html` contained several links opening in new tabs that could allow the new page to access the `window.opener` object and redirect the original page.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` for external links.
