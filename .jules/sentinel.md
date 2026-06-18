## 2024-06-17 - Reverse Tabnabbing Vulnerability

**Vulnerability:** Found multiple `target="_blank"` links in `index.html` without `rel="noopener noreferrer"`.
**Learning:** This exposes the application to reverse tabnabbing, allowing the opened page to redirect the original page to a malicious site.
**Prevention:** Always add `rel="noopener noreferrer"` when using `target="_blank"` on links.
