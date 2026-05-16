## 2024-05-15 - Reverse Tabnabbing Vulnerability
**Vulnerability:** Found multiple anchor tags using `target="_blank"` without `rel="noopener noreferrer"`.
**Learning:** Hardcoded static HTML pages often miss this standard security/privacy protection attribute on external links, making them susceptible to reverse tabnabbing attacks where newly opened pages can manipulate the original page.
**Prevention:** Establish a project-wide linting rule or pre-commit hook (e.g. using a basic regex or HTML linter) to enforce the inclusion of `rel="noopener noreferrer"` on all anchors with `target="_blank"`.
