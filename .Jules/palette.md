## 2024-05-11 - Static Site Image Accessibility
**Learning:** Found multiple instances where images had generic "alt text" or completely lacked alt attributes. For informational sites heavily relying on graphs and data visualizations alongside text, inferring alt descriptions strictly from surrounding text (headers, paragraph explanations) is crucial.
**Action:** Always scan for uninformative alt tags ("alt text") and use `sed -n '<start>,<end>p'` to determine the contextually correct description to add.
