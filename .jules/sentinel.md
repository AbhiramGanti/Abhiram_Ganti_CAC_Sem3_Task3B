## 2024-06-12 - Reverse Tabnabbing
**Vulnerability:** External links with `target="_blank"` missing the `rel="noopener noreferrer"` attribute.
**Learning:** This repo lacked the `rel="noopener noreferrer"` attribute on external links, which is a known vulnerability (reverse tabnabbing).
**Prevention:** Always ensure `rel="noopener noreferrer"` is included when using `target="_blank"` on external links.
