## 2024-06-28 - Self-closing tag variations in HTML parsing
**Learning:** The HTML files in this static repository use a mix of self-closing tag formats for images (`<img ... />` vs `<img ... >`). Simple string replacements that only look for `>` to inject attributes can create malformed tags like `<img .../ loading="lazy">` if they don't account for the `/>` variation.
**Action:** Always explicitly check for and handle the `/>` variation first before falling back to replacing `>` when writing automated modification scripts for HTML attributes.
