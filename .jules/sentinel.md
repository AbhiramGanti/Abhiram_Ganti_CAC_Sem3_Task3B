## 2024-03-24 - Fix Reverse Tabnabbing
**Vulnerability:** External links with `target="_blank"` were missing `rel="noopener noreferrer"`.
**Learning:** This is a common reverse tabnabbing vulnerability where the newly opened tab can gain access to the `window.opener` object and potentially navigate the original page to a malicious URL.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` on links to external domains to ensure the new page runs in a separate process and cannot access the `window.opener` object.