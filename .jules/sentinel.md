## 2024-05-24 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links (`target="_blank"`) in `index.html` lacked the `rel="noopener noreferrer"` attribute, exposing the application to reverse tabnabbing attacks where the newly opened tab could potentially control and manipulate the original page.
**Learning:** This static website relies heavily on standard HTML markup for content delivery and uses external links to reference data. Such external links opening in new tabs inherently risk reverse tabnabbing without explicit `rel` attribute protection.
**Prevention:** Always add `rel="noopener noreferrer"` whenever creating an anchor tag with `target="_blank"`.
