## 2024-05-24 - Missing noopener noreferrer on target="_blank" links
**Vulnerability:** External links opening in a new tab (`target="_blank"`) without `rel="noopener noreferrer"` were found in `index.html`.
**Learning:** This codebase heavily links out to external sources (e.g. survivalinternational.org, business-humanrights.org) but didn't include protections against reverse tabnabbing, allowing external pages to potentially manipulate the window.opener object and redirect the application tab to a malicious site.
**Prevention:** When adding or modifying external links with `target="_blank"`, always explicitly append `rel="noopener noreferrer"`.
