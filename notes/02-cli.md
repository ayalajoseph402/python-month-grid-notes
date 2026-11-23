# JSON command-line interface for Build a calendar month grid

The core function now has a reusable command-line entry point. It reads a single JSON document from standard input and prints a single JSON result to standard output. Diagnostics go to standard error, with exit status 2 on invalid input.

```sh
python3 cli.py < samples/single.json
```

Input:

```json
[
  2024,
  2
]
```

Expected output:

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

This case complements the first example. monthcalendar returns Monday-first weeks and uses zero for days outside the month. These zeros are placeholders, not dates.

The wrapper reads at most one MiB plus one byte to detect oversized input, serializes the result before printing, and rejects non-finite JSON numbers in output. This bounds input bytes, not algorithmic running time: do not expose the process directly to untrusted public traffic. Arguments are JSON data and are never evaluated as Python source.

Try an incomplete JSON value to observe exit status 2. An empty input file is invalid JSON, whereas a JSON empty string or list may be valid for the particular recipe. Keep standard output free of debug messages so another tool can consume it.
