## 2024-05-24 - Missing noopener noreferrer on external links
**Vulnerability:** Found multiple `target="_blank"` links without `rel="noopener noreferrer"`.
**Learning:** This is a classic reverse tabnabbing vulnerability where the newly opened page can access `window.opener` and potentially redirect the original page to a malicious site. Even in static HTML repositories, this pattern needs to be guarded against.
**Prevention:** Always pair `target="_blank"` with `rel="noopener noreferrer"` when linking to external domains.
