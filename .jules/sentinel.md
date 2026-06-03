## 2024-06-03 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links (`target="_blank"`) without `rel="noopener noreferrer"`.
**Learning:** Without `noopener` and `noreferrer`, newly opened external tabs have partial access to the original window object via `window.opener`, allowing them to navigate the original page to a malicious site (reverse tabnabbing).
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` on anchor tags.
