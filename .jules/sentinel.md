## 2024-05-24 - Reverse Tabnabbing Vulnerability
**Vulnerability:** External links (`target="_blank"`) missing `rel="noopener noreferrer"` in `index.html`.
**Learning:** Even static HTML applications without complex routing can introduce reverse tabnabbing risk by linking out to third parties without dropping parent tab references (`window.opener`).
**Prevention:** Always append `rel="noopener noreferrer"` whenever using `target="_blank"` on links to ensure external domains cannot manipulate the original window's location.
