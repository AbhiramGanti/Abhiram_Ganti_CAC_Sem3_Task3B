## 2024-05-18 - Deriving Context-Appropriate Alt Text

**Learning:** When adding `alt` text to images that serve as charts or conceptual visualizations in this codebase, providing a purely visual description of the placeholder (e.g., "Picture 1", or literal descriptions of the placeholder image) fails to provide meaningful context. The images are meant to illustrate specific data points or topics discussed in the surrounding text (like ST Household Tax Data or Tribal Displacement).
**Action:** Always derive the `alt` text from the surrounding document context, particularly preceding or succeeding headings (e.g., `<h2>`), to ensure the description accurately reflects the intended purpose of the image within the article, preventing placeholder mismatches and improving screen reader utility.
