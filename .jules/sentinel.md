## 2024-06-10 - Fix Reverse Tabnabbing
**Vulnerability:** External links with target="_blank" missing rel="noopener noreferrer".
**Learning:** This static site lacked modern security attributes for external links, potentially allowing target sites to control the window object via window.opener, leading to phishing or malicious redirections.
**Prevention:** Always include rel="noopener noreferrer" when adding target="_blank" to anchor tags.
