## 2024-05-23 - Reverse Tabnabbing Vulnerability
**Vulnerability:** Found `target="_blank"` links without `rel="noopener noreferrer"` attribute.
**Learning:** This is a security risk where the newly opened page can access the original page's window object via `window.opener`, potentially redirecting the original page to a phishing site.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` for external links to prevent reverse tabnabbing.
