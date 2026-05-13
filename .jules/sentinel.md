## 2024-05-19 - Reverse Tabnabbing in HTML static site
**Vulnerability:** External links opening in a new tab with `target="_blank"` without the `rel="noopener noreferrer"` attribute.
**Learning:** For a static HTML site like this one, it is easy to forget `rel="noopener noreferrer"` for `target="_blank"` links because there is no framework linter to catch it. Without this attribute, the new tab may access the `window.opener` object, leading to a reverse tabnabbing vulnerability (security and performance issue).
**Prevention:** Always add `rel="noopener noreferrer"` to external links that use `target="_blank"`. Add HTML linting to static site projects if possible.
