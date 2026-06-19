## 2024-06-18 - Prevent Reverse Tabnabbing
**Vulnerability:** External links with `target="_blank"` were missing `rel="noopener noreferrer"`.
**Learning:** This missing attribute allows the newly opened tab to access the original window's `window.opener` object, potentially leading to phishing or unwanted redirects (Reverse Tabnabbing).
**Prevention:** Always add `rel="noopener noreferrer"` when using `target="_blank"` on external links to ensure the new tab runs in a separate process without access to the original window.
