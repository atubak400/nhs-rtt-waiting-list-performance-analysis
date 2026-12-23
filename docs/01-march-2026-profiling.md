# March 2026 RTT Data Profiling

This document records the Python checks carried out on the revised March 2026 NHS England Referral to Treatment extract. The notebook and source CSV are kept in the local working project folder.

## 1. Preview the March extract

**Why I ran it.** I wanted to understand what one row represents before testing the full file. I selected six columns and displayed the first 10 rows.

```python
from pathlib import Path

import pandas as pd

march_file = Path("data/raw/March-2026-full-extract-revised.csv")

columns = [
    "Period",
    "Provider Org Name",
    "Commissioner Org Name",
    "RTT Part Description",
    "Treatment Function Name",
    "Total All",
]

march_sample = pd.read_csv(march_file, usecols=columns, nrows=10)
display(march_sample[columns])
```

**What I found.** For Buckshaw Hospital and National Commissioning Hub 1, the preview showed one incomplete General Surgery pathway and one incomplete Urology pathway. The `Total` row showed two incomplete pathways for that group.

## 2. Check whether the five-column row key is unique

**Why I ran it.** I wanted to know whether any two rows in the full March file shared the same reporting period, provider, commissioner, RTT activity, and treatment function. This cell uses `march_file` and `pandas` from the first cell.

```python
row_key = [
    "Period",
    "Provider Org Code",
    "Commissioner Org Code",
    "RTT Part Type",
    "Treatment Function Code",
]

march_keys = pd.read_csv(march_file, usecols=row_key, dtype="string")
repeated_keys = march_keys.duplicated(subset=row_key, keep=False)

print("Rows checked:", len(march_keys))
print("Rows sharing a key:", repeated_keys.sum())

display(march_keys.loc[repeated_keys, row_key].head(10))
```

**What I found.** The check examined 184,184 rows and found zero rows sharing a key. The five columns together uniquely identified each row in the March extract. The table below the counts was empty because it was set up to display only rows that shared a key.