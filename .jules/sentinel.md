## 2024-05-24 - Missing rel="noopener noreferrer" for target="_blank"
**Vulnerability:** Reverse tabnabbing vulnerability where `target="_blank"` was used without `rel="noopener noreferrer"`.
**Learning:** Found an instance in a simple static site where external links were missing this security attribute.
**Prevention:** Always add `rel="noopener noreferrer"` when using `target="_blank"` on external links to prevent the opened page from controlling the referring page.
