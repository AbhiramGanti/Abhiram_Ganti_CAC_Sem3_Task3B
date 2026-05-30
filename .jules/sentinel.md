## 2024-05-29 - Reverse Tabnabbing in Static Website
**Vulnerability:** Found multiple `target="_blank"` links without `rel="noopener noreferrer"` attributes across `index.html`.
**Learning:** This codebase is a static HTML site that frequently links to external domains (e.g., survivalinternational.org, science.gov). Without the `noopener noreferrer` attributes, external pages can gain access to the `window.opener` object, which allows them to redirect the original page to a malicious URL (Reverse Tabnabbing).
**Prevention:** Whenever adding external links (`target="_blank"`), always include `rel="noopener noreferrer"` to prevent the newly opened tab from manipulating the origin tab.
