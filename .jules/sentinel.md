## 2024-05-24 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links with `target="_blank"` lack `rel="noopener noreferrer"`.
**Learning:** Using `target="_blank"` without `rel="noopener noreferrer"` allows the newly opened tab to access the original page's `window.opener` object, potentially leading to reverse tabnabbing attacks where the original page is redirected to a malicious site.
**Prevention:** Always add `rel="noopener noreferrer"` to external links that open in a new tab.
