## 2024-05-22 - Fix Reverse Tabnabbing Vulnerability
**Vulnerability:** External references using `target="_blank"` were missing `rel="noopener noreferrer"`.
**Learning:** The codebase has a pattern of linking out to external resources or references (articles, reports) missing the `noopener` and `noreferrer` directives, introducing reverse tabnabbing risks which can allow an external page to take control of the referring page.
**Prevention:** Always include `rel="noopener noreferrer"` when using `target="_blank"` on anchor tags.
