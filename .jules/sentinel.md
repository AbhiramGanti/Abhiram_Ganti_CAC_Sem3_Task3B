## 2024-05-24 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links using `target="_blank"` without `rel="noopener noreferrer"`.
**Learning:** This codebase frequently uses external links to open in new tabs, but neglects to include the `rel` attribute, exposing users to reverse tabnabbing attacks where the newly opened page can maliciously manipulate the original page's location using `window.opener`.
**Prevention:** Always append `rel="noopener noreferrer"` to anchor tags when using `target="_blank"`.
