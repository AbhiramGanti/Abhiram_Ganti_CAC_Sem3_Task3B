## 2026-05-10 - [Reverse Tabnabbing in HTML Files]
**Vulnerability:** Found multiple anchor tags (`<a>`) using `target="_blank"` without the `rel="noopener noreferrer"` attribute, exposing the site to reverse tabnabbing attacks.
**Learning:** External links opened in a new tab without protection allow the newly opened page to retain a reference to the original page's `window` object via `window.opener`. A malicious external site could exploit this to navigate the original page to a phishing or malicious URL.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` on external links to sever the `window.opener` connection.
