## 2024-06-15 - Prevent Reverse Tabnabbing
**Vulnerability:** External links (`<a target="_blank">`) lacked the `rel="noopener noreferrer"` attribute.
**Learning:** This exposes the application to reverse tabnabbing, where a newly opened malicious page can use `window.opener` to navigate the original page to a phishing site or execute malicious scripts in its context.
**Prevention:** Always add `rel="noopener noreferrer"` to any `<a>` tag that opens an external link in a new tab (`target="_blank"`).
