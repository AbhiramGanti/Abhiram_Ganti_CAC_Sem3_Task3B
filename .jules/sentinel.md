## 2024-10-18 - Missing rel="noopener noreferrer" on external links
**Vulnerability:** External links with `target="_blank"` were missing the `rel="noopener noreferrer"` attribute, leading to potential reverse tabnabbing (where the opened tab has access to the original window object).
**Learning:** This static website contains numerous hardcoded external links that open in new tabs, lacking standard modern HTML security attributes for managing window context.
**Prevention:** Future anchor tag additions must include `rel="noopener noreferrer"` alongside `target="_blank"` natively.
