## 2024-05-24 - Target Blank Reverse Tabnabbing
**Vulnerability:** External links (`<a target="_blank">`) lacked `rel="noopener noreferrer"`, exposing the page to reverse tabnabbing.
**Learning:** In static HTML sites, this pattern is often repeated frequently due to manual authoring. The fix required a regex-based Python script instead of `sed` to avoid adding duplicate attributes to links that might already have them.
**Prevention:** Ensure all external links include `rel="noopener noreferrer"` by default in templates, or use a linter rule to enforce this pattern during development.
