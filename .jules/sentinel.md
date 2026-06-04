## 2025-06-04 - Prevent Reverse Tabnabbing
**Vulnerability:** Found `target="_blank"` links without `rel="noopener noreferrer"` attributes.
**Learning:** External links opening in new tabs without `noopener noreferrer` expose the site to reverse tabnabbing attacks, where the newly opened page gains access to the original window object via `window.opener` and can navigate it to a malicious URL.
**Prevention:** Always add `rel="noopener noreferrer"` to any external link that uses `target="_blank"`.
