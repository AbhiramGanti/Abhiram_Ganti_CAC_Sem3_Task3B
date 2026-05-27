## 2024-05-27 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links with `target="_blank"` missing `rel="noopener noreferrer"`.
**Learning:** This exposes the site to Reverse Tabnabbing, allowing the newly opened tab to potentially manipulate the `window.opener` object to run malicious scripts or redirect the original page.
**Prevention:** Always add `rel="noopener noreferrer"` to external links that open in a new tab (`target="_blank"`).
