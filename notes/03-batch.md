# Ordered batch processing for Convert dates to ISO weeks

`batch.py` accepts an outer JSON array containing separate inputs. This is an extra level of nesting when `solve` itself accepts a list. It produces one result envelope per item, preserving input order and zero-based position.

```sh
python3 batch.py < samples/batch.json
```

The batch covers these three input/output pairs:

## Case 1

Input:
```json
"2021-01-01"
```

Result:
```json
{
  "year": 2020,
  "week": 53,
  "weekday": 5
}
```

## Case 2

Input:
```json
"2026-01-01"
```

Result:
```json
{
  "year": 2026,
  "week": 1,
  "weekday": 4
}
```

## Case 3

Input:
```json
"2024-12-30"
```

Result:
```json
{
  "year": 2025,
  "week": 1,
  "weekday": 1
}
```

## Partial failures

Each successful item has `ok: true` and `result`. A failed item has `ok: false` and an exception type; later items still run. Exit status 1 means at least one item failed, while status 2 means the batch envelope itself was invalid. An empty outer array is a valid empty batch.

ISO week years can differ from calendar years near New Year. Weeks start on Monday and week one contains the first Thursday.

The implementation processes sequentially, avoiding shared-state concurrency and keeping output order predictable. Input is limited to one MiB and 1000 items; this version materializes all results in memory. The next lesson removes that whole-batch memory requirement with line-oriented processing.
