## 2024-06-25 - Python re.sub quoting
**Learning:** When using Python `re.sub` for string replacement via `run_in_bash_session`, escaping double quotes inside a double-quoted raw string (e.g., `r"\1 attr=\"value\">"`) will incorrectly write literal backslashes to the modified file.
**Action:** Always enclose raw replacement strings in single quotes (e.g., `r'\1 attr="value">'`) when executing Python scripts via `run_in_bash_session` to avoid literal backslashes in the output.
