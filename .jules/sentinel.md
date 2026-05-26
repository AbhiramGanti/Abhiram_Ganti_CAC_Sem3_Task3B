## 2024-05-26 - Prevent Reverse Tabnabbing Vulnerability
**Vulnerability:** External links opening in a new tab without `rel="noopener noreferrer"` can expose the originating page to cross-origin reverse tabnabbing attacks via the `window.opener` property.
**Learning:** This codebase lacked security attributes on its `target="_blank"` anchor tags, meaning malicious external sites could potentially hijack the application's page by manipulating `window.opener.location`.
**Prevention:** Always append `rel="noopener noreferrer"` to anchor tags that use `target="_blank"`. This should ideally be automated via linting rules for HTML/JSX/TSX or explicitly included during code review to maintain defense-in-depth on statically hosted projects.
