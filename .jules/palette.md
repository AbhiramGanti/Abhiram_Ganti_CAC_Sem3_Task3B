## 2025-02-20 - Adding alt attributes accurately based on surrounding text context
**Learning:** When modifying `alt` attributes based on the surrounding HTML content, relying heavily on explicit, tightly targeted line verification using tools like `sed -n` avoids dangerous guesswork and truncation caused by generalized `grep` calls, enabling the specific alignment of image tags to their semantic context without breaking structure or introducing hallucinations.
**Action:** Always fetch the immediate surrounding context explicitly in the terminal output before writing text modification logic.
