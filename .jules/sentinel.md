## 2024-06-14 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links with `target="_blank"` missing `rel="noopener noreferrer"`.
**Learning:** In a static HTML site without a framework that automatically injects these attributes, external links can expose the site to reverse tabnabbing attacks, allowing the newly opened page to potentially redirect the original page to a malicious site.
**Prevention:** Always add `rel="noopener noreferrer"` to any link that uses `target="_blank"`.
