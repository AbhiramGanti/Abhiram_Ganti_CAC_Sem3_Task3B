## 2024-05-01 - Reverse Tabnabbing Vulnerability
**Vulnerability:** Found `<a>` tags with `target="_blank"` without the `rel="noopener noreferrer"` attribute.
**Learning:** Using `target="_blank"` without `noopener` or `noreferrer` allows the newly opened tab to access the `window.opener` API. This is a reverse tabnabbing vulnerability where the malicious page can redirect the original page to a phishing site.
**Prevention:** Always add `rel="noopener noreferrer"` when using `target="_blank"` in links to external sites to prevent the new tab from accessing the `window.opener` object.
