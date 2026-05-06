## 2024-05-24 - Reverse Tabnabbing Vulnerability
**Vulnerability:** Found multiple anchor tags (`<a>`) using `target="_blank"` without the `rel="noopener noreferrer"` attribute in `index.html`.
**Learning:** When `target="_blank"` is used, the newly opened tab retains a reference to the original window via `window.opener`. A malicious site opened in the new tab can manipulate the original window's location (e.g., `window.opener.location = newURL`), potentially redirecting the user to a phishing site. This is a common pattern in static HTML files where links to external, less-trusted sites are added.
**Prevention:** Always append `rel="noopener noreferrer"` when using `target="_blank"` to sever the connection between the original window and the newly opened window.
