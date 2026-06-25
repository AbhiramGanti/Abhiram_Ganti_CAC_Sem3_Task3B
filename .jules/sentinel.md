## 2024-06-25 - Reverse Tabnabbing in external links
**Vulnerability:** External links with `target="_blank"` lacked `rel="noopener noreferrer"`.
**Learning:** Found multiple instances of `target="_blank"` missing the required `rel="noopener noreferrer"` attributes in `index.html`. This allows the newly opened tab to retain a reference to the opening window via `window.opener`, opening the door to reverse tabnabbing (phishing) attacks.
**Prevention:** Always include `rel="noopener noreferrer"` when setting `target="_blank"` on links that go to external, potentially untrusted sites.