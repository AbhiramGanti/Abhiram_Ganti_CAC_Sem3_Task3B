## 2025-02-14 - Fix Reverse Tabnabbing Vulnerability
**Vulnerability:** External links (target="_blank") in index.html were missing the rel="noopener noreferrer" attribute, creating a reverse tabnabbing vulnerability where the newly opened tab could maliciously redirect the original page.
**Learning:** Found multiple instances of target="_blank" without rel attributes. Using simple python string replacement ensures the fix is applied accurately without relying on complex regex, as long as care is taken to make the modification idempotent (e.g., removing any existing correct attributes before applying them globally).
**Prevention:** Always pair target="_blank" with rel="noopener noreferrer" in HTML templates or use a linter to enforce this rule automatically.
