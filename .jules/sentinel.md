## 2024-06-13 - Prevent Reverse Tabnabbing
**Vulnerability:** External links (`target="_blank"`) missing `rel="noopener noreferrer"` attribute.
**Learning:** Found multiple external links without the `noopener noreferrer` attributes. This can allow the newly opened tab to potentially hijack the original tab's window object via `window.opener`, posing a security risk known as reverse tabnabbing.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` on links pointing to external domains.
