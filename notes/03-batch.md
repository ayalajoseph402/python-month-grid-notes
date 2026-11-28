# Ordered batch processing for Build a calendar month grid

`batch.py` accepts an outer JSON array containing separate inputs. This is an extra level of nesting when `solve` itself accepts a list. It produces one result envelope per item, preserving input order and zero-based position.

```sh
python3 batch.py < samples/batch.json
```

The batch covers these three input/output pairs:

## Case 1

Input:
```json
[
  2026,
  2
]
```

Result:
```json
[
  [
    0,
    0,
    0,
    0,
    0,
    0,
    1
  ],
  [
    2,
    3,
    4,
    5,
    6,
    7,
    8
  ],
  [
    9,
    10,
    11,
    12,
    13,
    14,
    15
  ],
  [
    16,
    17,
    18,
    19,
    20,
    21,
    22
  ],
  [
    23,
    24,
    25,
    26,
    27,
    28,
    0
  ]
]
```

## Case 2

Input:
```json
[
  2024,
  2
]
```

Result:
```json
[
  [
    0,
    0,
    0,
    1,
    2,
    3,
    4
  ],
  [
    5,
    6,
    7,
    8,
    9,
    10,
    11
  ],
  [
    12,
    13,
    14,
    15,
    16,
    17,
    18
  ],
  [
    19,
    20,
    21,
    22,
    23,
    24,
    25
  ],
  [
    26,
    27,
    28,
    29,
    0,
    0,
    0
  ]
]
```

## Case 3

Input:
```json
[
  2026,
  11
]
```

Result:
```json
[
  [
    0,
    0,
    0,
    0,
    0,
    0,
    1
  ],
  [
    2,
    3,
    4,
    5,
    6,
    7,
    8
  ],
  [
    9,
    10,
    11,
    12,
    13,
    14,
    15
  ],
  [
    16,
    17,
    18,
    19,
    20,
    21,
    22
  ],
  [
    23,
    24,
    25,
    26,
    27,
    28,
    29
  ],
  [
    30,
    0,
    0,
    0,
    0,
    0,
    0
  ]
]
```

## Partial failures

Each successful item has `ok: true` and `result`. A failed item has `ok: false` and an exception type; later items still run. Exit status 1 means at least one item failed, while status 2 means the batch envelope itself was invalid. An empty outer array is a valid empty batch.

monthcalendar returns Monday-first weeks and uses zero for days outside the month. These zeros are placeholders, not dates.

The implementation processes sequentially, avoiding shared-state concurrency and keeping output order predictable. Input is limited to one MiB and 1000 items; this version materializes all results in memory. The next lesson removes that whole-batch memory requirement with line-oriented processing.
