# Monthly RTT Row Key Validation — 2025/26

## Why I ran the check

The first check found that five columns together uniquely identified every row in the revised March 2026 extract. I repeated the check across all 12 monthly files to see whether the same combination worked throughout the financial year.

The five columns were `Period`, `Provider Org Code`, `Commissioner Org Code`, `RTT Part Type`, and `Treatment Function Code`. A row was flagged if another row in the same file had the same values in all five columns.

## Python code

This cell reuses the `row_key` list from the [March profiling notebook notes](01-march-2026-profiling.md). It reads the five key columns from each CSV in `data/raw` and reports one summary row per file.

```python
monthly_results = []

for csv_file in sorted(Path("data/raw").glob("*.csv")):
    monthly_keys = pd.read_csv(csv_file, usecols=row_key, dtype="string")
    repeated_keys = monthly_keys.duplicated(subset=row_key, keep=False)

    monthly_results.append({
        "File": csv_file.name,
        "Rows checked": len(monthly_keys),
        "Rows sharing a key": repeated_keys.sum(),
    })

display(pd.DataFrame(monthly_results))
```

## Results

| Reporting month | Rows checked | Rows sharing a key |
|---|---:|---:|
| April 2025 | 183,735 | 0 |
| May 2025 | 183,418 | 0 |
| June 2025 | 184,744 | 0 |
| July 2025 | 184,568 | 0 |
| August 2025 | 179,028 | 0 |
| September 2025 | 184,484 | 0 |
| October 2025 | 185,742 | 0 |
| November 2025 | 180,291 | 0 |
| December 2025 | 179,823 | 0 |
| January 2026 | 183,417 | 0 |
| February 2026 | 181,233 | 0 |
| March 2026 | 184,184 | 0 |
| **Total** | **2,194,667** | **0** |

## What the results mean

Every file returned zero rows sharing a key. The five columns together uniquely identified each row **within its monthly extract**. This confirms that the same combination worked in all 12 files checked.

## Check for blank values in the row key

### Why I ran the check

The uniqueness check showed that no two rows in the same file shared all five key values. A row can be unique even if one of its key fields is blank, so I ran a separate check to confirm that every row had a value in all five fields.

### Python code

The code reuses the same `row_key` list. It treats empty cells and cells containing only whitespace as blank. For each file, it counts the rows with at least one blank key field and reports the number of blanks in each key column.

```python
blank_key_results = []

for csv_file in sorted(Path("data/raw").glob("*.csv")):
    monthly_keys = pd.read_csv(
        csv_file, usecols=row_key, dtype="string", keep_default_na=False
    )
    blank_fields = monthly_keys.apply(lambda column: column.str.strip().eq(""))

    blank_key_results.append({
        "File": csv_file.name,
        "Rows with a blank key field": blank_fields.any(axis=1).sum(),
        **blank_fields.sum().to_dict(),
    })

display(pd.DataFrame(blank_key_results))
```

### Results and interpretation

Across **2,194,667 rows** in all **12 monthly extracts**, **zero rows** had a blank in any of the five key columns. Taken together, the two checks show that every row had all five key values and that each combination was unique within its monthly file.
