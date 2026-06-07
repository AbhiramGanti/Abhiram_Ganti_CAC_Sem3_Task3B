## 2024-06-07 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links with `target="_blank"` missing `rel="noopener noreferrer"`.
**Learning:** This codebase lacked protection against reverse tabnabbing, which can allow an opened external site to manipulate the `window.opener` object to execute a phishing attack or redirect the original page.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` on links to external domains.
