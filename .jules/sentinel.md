## 2024-11-13 - [Reverse Tabnabbing]
**Vulnerability:** External links (`target="_blank"`) missing `rel="noopener noreferrer"` found in index.html.
**Learning:** Found multiple instances where the target blank was used. This allows newly opened tabs to potentially hijack the original window's navigation.
**Prevention:** Always add `rel="noopener noreferrer"` or at least `rel="noopener"` to any link that uses `target="_blank"`.