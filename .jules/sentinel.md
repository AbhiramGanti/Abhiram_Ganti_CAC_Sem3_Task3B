## 2025-02-24 - Missing rel="noopener noreferrer" on target="_blank" links
**Vulnerability:** External links opening in new tabs (`target="_blank"`) lacked the `rel="noopener noreferrer"` attribute.
**Learning:** This exposes the originating page to reverse tabnabbing, a phishing attack where the opened page gains access to the original page's `window.opener` object.
**Prevention:** Always add `rel="noopener noreferrer"` when using `target="_blank"` on external links to securely isolate the execution contexts.
