---
title: Algorithm matrix
description: What is inside .algmatrix.json
sidebar:
  order: 22
---

How OPZX7's and OP24's operators are connected, and how much feedback each has (from 4.5.0).

| | |
| --- | --- |
| **Extension** | `.algmatrix.json` / `.algmatrix.yaml` |
| **format** | `algMatrix` |
| **version** | `1` |
| **Export / import** | UTILITY's [EX]ALG/FB / [IM]ALG/FB, or a right-click on the ALGORITHM/FEEDBACK heading |

## Shape

```json
{
  "format": "algMatrix",
  "version": 1,
  "values": {
    "numOps": 8,
    "algMatrix": {
      "ops": [
        {
          "isCarrier": true,
          "mod": [0, 1, 0, 0, 0, 0, 0, 0],
          "fbMod": [1, 0, 0, 0, 0, 0, 0, 0]
        }
      ]
    },
    "feedback1": 0.0,
    "feedback2": 0.0
  }
}
```

The reader checks `format` at the root and will not open a file that does not match. Unlike the other files,
**connections that are not written are cleared.** The file replaces the current routing rather than adding to it.

## Contents

| Key | Type | What it holds |
| --- | --- | --- |
| `numOps` | integer | Number of operators: 8 for OPZX7, 24 for OP24 |
| `algMatrix.ops` | list | One entry per operator, `numOps` of them, starting from OP1 |
| `feedback1` and on | decimal | That operator's FB amount (-8.0 to 8.0) |

Each entry in `ops` holds:

| Key | Type | What it holds |
| --- | --- | --- |
| `isCarrier` | boolean | Whether it goes to the output (OUT) |
| `mod` | list of 0 / 1 | One row of the ROUTING grid |
| `fbMod` | list of 0 / 1 | One row of the FEEDBACK grid |

## Between OPZX7 and OP24

The shape is the same, so each can read the other's files.

- When OPZX7 reads a file written by OP24, OP9 and up are skipped
- When OP24 reads a file written by OPZX7, connections from OP9 on are cleared and FB returns to its default
- On OPZX7, loading one switches the mode to the algorithm matrix

For where the files live, see [File formats and locations](/2686V-v4-Manual/en/files/format/).
