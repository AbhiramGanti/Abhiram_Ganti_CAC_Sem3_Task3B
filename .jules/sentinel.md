## 2024-06-25 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links (`target="_blank"`) missing `rel="noopener noreferrer"`.
**Learning:** Found multiple instances where links could be hijacked by destination pages due to missing security attributes.
**Prevention:** Always append `rel="noopener noreferrer"` to external links using `target="_blank"`.
