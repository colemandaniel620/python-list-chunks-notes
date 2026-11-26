# Ordered batch processing for Split a list into chunks

`batch.py` accepts an outer JSON array containing separate inputs. This is an extra level of nesting when `solve` itself accepts a list. It produces one result envelope per item, preserving input order and zero-based position.

```sh
python3 batch.py < samples/batch.json
```

The batch covers these three input/output pairs:

## Case 1

Input:
```json
{
  "items": [
    1,
    2,
    3,
    4,
    5
  ],
  "size": 2
}
```

Result:
```json
[
  [
    1,
    2
  ],
  [
    3,
    4
  ],
  [
    5
  ]
]
```

## Case 2

Input:
```json
{
  "items": [],
  "size": 3
}
```

Result:
```json
[]
```

## Case 3

Input:
```json
{
  "items": [
    1
  ],
  "size": 5
}
```

Result:
```json
[
  [
    1
  ]
]
```

## Partial failures

Each successful item has `ok: true` and `result`. A failed item has `ok: false` and an exception type; later items still run. Exit status 1 means at least one item failed, while status 2 means the batch envelope itself was invalid. An empty outer array is a valid empty batch.

The final chunk may be shorter. A positive chunk size is required; a zero size raises ValueError instead of creating an infinite loop.

The implementation processes sequentially, avoiding shared-state concurrency and keeping output order predictable. Input is limited to one MiB and 1000 items; this version materializes all results in memory. The next lesson removes that whole-batch memory requirement with line-oriented processing.
