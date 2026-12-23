---
title: MIDI settings
description: What is inside .midiParam.json
sidebar:
  order: 21
---

The settings of the MIDI section (from 4.5.0).

| | |
| --- | --- |
| **Extension** | `.midiParam.json` / `.midiParam.yaml` |
| **format** | `midi` |
| **version** | `1` |
| **Export / import** | "Export" / "Import" in the MIDI section |

The defaults file, `midi_std.params.json`, has the same contents. That one is always written as JSON.

## Shape

```json
{
  "format": "midi",
  "version": 1,
  "values": {
    "monoMode": true,
    "useVelocity": true,
    "fixedVelocity": 1.0,
    "pitchResetOnLegato": true
  }
}
```

The reader checks `format` at the root and **will not open a file that does
not match**. **Anything you leave out keeps its current value** — it is not
reset to the default.

## Contents

| Key | Knob | Type | Range | Default |
| --- | --- | --- | --- | ---: |
| `monoMode` | MonoPhonic | boolean | false / true | true (false on OP24V) |
| `useVelocity` | Use Velocity | boolean | false / true | true |
| `fixedVelocity` | Fixed Velocity | decimal | 0 – 1 | 1 |
| `pitchResetOnLegato` | PitchEnv Reset On Legato | boolean | false / true | true |

For how the settings are used, see [MIDI](/2686V-v4-Manual/en/chips/common/#midi).

For where the files live, see [File formats and locations](/2686V-v4-Manual/en/files/format/).
