---
title: Effect order
description: What is inside .fxo.json
sidebar:
  order: 51
---

Holds nothing but the order the effects run in.

| | |
| --- | --- |
| **Extension** | `.fxo.json` / `.fxo.yaml` |
| **format** | `fxOrder` |
| **version** | `1` |
| **Export / import** | the FX Order's [EX] / [IM] |

Loading can also pick `.2fx`, `.2fx.json` and `.2fx.yaml` (from 4.5.0). If the file does not hold an
effect order, you are told so and nothing changes.

## Shape

```json
{
  "format": "fxOrder",
  "version": 1,
  "values": {
    "order": [
      "filter", "eq3b", "tremolo", "vibrato",
      "modernBitCrusher", "delay", "reverb", "sfcEcho"
    ]
  }
}
```

## Names

| Name | Effect |
| --- | --- |
| `filter` | Filter |
| `eq3b` | 3-band EQ |
| `tremolo` | Tremolo |
| `vibrato` | Vibrato |
| `modernBitCrusher` | Bit crusher |
| `delay` | Delay |
| `reverb` | Reverb |
| `sfcEcho` | SFC echo |
| `pcmBitCrusher` | PCM bit crusher (**2686VFX only**) |
| `noiseReduction` | Noise reduction (**2686VFX only**; since 3.6.3) |

**They are held by name, not by position.** Move a file between plugins that
carry different numbers of effects and nothing shifts into the wrong slot.

Names it does not know are skipped, and effects the file does not mention go to
the end. A file written by 2686VFX loads on the instruments without breaking.

## Label

`values` also holds the [label](/2686V-v4-Manual/en/guide/screen/#labels-that-remember-a-file) and the name of the last file loaded or saved (from 4.5.0).

| Key | Type | What it holds |
| --- | --- | --- |
| `FX_ORDER_LABEL` | string | The FX order label, up to 64 characters |
| `FX_ORDER_FILENAME` | string | The file name, extension included |

For where the files live, see [File formats and locations](/2686V-v4-Manual/en/files/format/).
