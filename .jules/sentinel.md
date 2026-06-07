## 2024-05-24 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links using `target="_blank"` without `rel="noopener noreferrer"`.
**Learning:** External links that open in a new tab without `rel="noopener noreferrer"` expose the site to reverse tabnabbing vulnerabilities, where the newly opened tab gains partial control over the original tab via the `window.opener` object.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` on external links.
