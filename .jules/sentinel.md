## 2024-05-30 - Reverse Tabnabbing Vulnerability
**Vulnerability:** Found `target="_blank"` attributes on anchor tags without `rel="noopener noreferrer"`, exposing the application to reverse tabnabbing.
**Learning:** This occurs when external links are opened in a new tab, allowing the newly opened page to potentially control the `window.opener` object of the original page, creating a security risk for phishing or malicious redirects.
**Prevention:** Ensure all `target="_blank"` anchor tags include `rel="noopener noreferrer"` to prevent the new page from having access to the original page's context.
