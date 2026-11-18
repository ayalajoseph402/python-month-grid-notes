# Build a calendar month grid: implementation

## What the example does

monthcalendar returns Monday-first weeks and uses zero for days outside the month. These zeros are placeholders, not dates.

The public function is `solve(value)`. The JSON input contract can be seen in this concrete example:

```json
[
  2026,
  2
]
```

Expected result:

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

Run `python3 example.py` for the Python representation of the result. `solution.py` contains the full implementation and can also be imported by another script.

## Scope

The function implements exactly the behavior described above. It does not perform network or filesystem access. Python exceptions indicate unsupported input; the next lesson turns them into a command-line error response. Review the limitations before reusing it in an application.
