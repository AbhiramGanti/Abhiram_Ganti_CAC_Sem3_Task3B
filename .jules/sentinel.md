## 2024-05-31 - Reverse Tabnabbing Vulnerability
**Vulnerability:** Found multiple external links (`target="_blank"`) missing `rel="noopener noreferrer"` attributes.
**Learning:** This static website has several external citations/links that open in new tabs but lack protection against reverse tabnabbing, allowing newly opened tabs to potentially redirect the original page to a malicious site.
**Prevention:** Always include `rel="noopener noreferrer"` when adding `target="_blank"` to anchor tags to prevent reverse tabnabbing and improve security.
