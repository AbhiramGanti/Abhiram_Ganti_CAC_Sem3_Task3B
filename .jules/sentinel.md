## 2026-05-25 - Fix Reverse Tabnabbing
**Vulnerability:** Found `target="_blank"` on links without `rel="noopener noreferrer"`. This is a reverse tabnabbing vulnerability where the newly opened page can exploit `window.opener` to navigate the original page to a malicious URL.
**Learning:** This static site opens multiple external references in new tabs, exposing users to cross-origin phishing attacks if any of those referenced sites are compromised or re-registered.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` in static HTML content.
