# Airbnb data analysis

Portfolio adaptation of a supplied Python data-processing coursework notebook (Assessment 3A), continuing an earlier Airbnb Open Data exercise. It covers cleaning, IQR filtering, visualisation and correlations by room type. Interpretation notes describe what to look for. No dataset, computed results or SQL database is included. Redistribution licences for the source and data are unverified. Confirm permissions before sharing.

## Local use

Use a Python 3 Jupyter environment with IPython, pandas, NumPy, Matplotlib and seaborn. Set file_path in section 2 to an authorised local Airbnb Open Data CSV with the original schema, outside the repository.

Treat data and generated outputs as private. Free text may contain credential-like strings, and coordinates or neighbourhoods may identify locations. Use a private working copy and keep outputs out of Git.

## Changes from the supplied notebook

Cell numbers start at 1 and include Markdown. Order and analysis calculations are unchanged.

- All 54 cells have fresh sequential IDs and empty metadata. Removed notebook metadata including Colab and kernel settings. Set execution counts to null and output lists to empty. The source had no saved outputs.
- Cells 1–2 replace student and course headings and assessment references with a neutral introduction, and replace Drive dependency notes with IPython.
- Cells 4–5 replace Drive instructions, import, mount and hardcoded path with a local Path placeholder and file check. Load errors now stop the cell instead of being caught and printed. CSV parsing options are unchanged.
- Cell 7 reports preview dimensions instead of printing first and last records.
- Cell 8 repairs the only syntax error by escaping the literal line break before “Original column names” as a newline inside the string.
- Cells 52–53 make export opt-in via export_cleaned. The cleaned CSV uses the input stem plus _cleaned.csv beside the input, refuses overwrite and omits the path from the confirmation. The final shape remains visible.
- Cell 54 replaces completion and submission language with a scope summary and retains the topic list.

Review was static only. No notebook code was run and no results were verified.
