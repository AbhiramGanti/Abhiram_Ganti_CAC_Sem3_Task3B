## 2024-05-24 - Missing rel="noopener noreferrer" on target="_blank" Links
**Vulnerability:** External links opening in a new tab (`target="_blank"`) lack `rel="noopener noreferrer"`, exposing the site to reverse tabnabbing (where the opened page gains access to the original page's `window` object).
**Learning:** This is a common oversight in static HTML pages where external links are manually added without proper security attributes.
**Prevention:** Ensure all external links with `target="_blank"` include `rel="noopener noreferrer"` to prevent malicious pages from hijacking the original tab.
