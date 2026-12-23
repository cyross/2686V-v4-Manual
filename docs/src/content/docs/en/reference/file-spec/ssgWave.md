---
title: PSG/SSG waves
description: What is inside .ssgOptional.json / .ssgDuty.json / .ssgTri.json / .ssgNoise.json
sidebar:
  order: 23
---

The files for each section that appears when an OPZX7 or OP24 operator uses
[PSG/SSG waves](/2686V-v4-Manual/en/chips/opzx7/#psgssg-waves) (from 4.5.0). Read and write them by right-clicking the section's
heading. The version is `1` for all of them.

| Extension | format | Section |
| --- | --- | --- |
| `.toneNoise.json` | `toneNoise` | FORM (the same file as [tone and noise](/2686V-v4-Manual/en/reference/file-spec/tonenoise/)) |
| `.ssgOptional.json` | `ssgOptional` | OPTIONAL |
| `.ssgDuty.json` | `ssgDuty` | DUTY |
| `.ssgTri.json` | `ssgTri` | TRIANGLE / SAW |
| `.ssgNoise.json` | `ssgNoise` | NOISE |

DUTY RATIO ENVELOPE and PEAK RATIO ENVELOPE use the same `.dutyEnv.json` / `.peakEnv.json` as the SSG channel.

## Shape

```json
{
  "format": "ssgDuty",
  "version": 1,
  "values": {
    "dutyMode": 0,
    "dutyPreset": 0,
    "dutyVar": 0.5
  }
}
```

The reader checks `format` at the root and **will not open a file that does
not match**. **Anything you leave out keeps its current value** — it is not
reset to the default.

## Inside OPTIONAL

| Key | Type | What it holds |
| --- | --- | --- |
| `speed` | decimal | Playback rate |
| `holdEnable`, `holdCount`, `holdTarget`, `holdMin`, `holdMax` | — | [HOLD](/2686V-v4-Manual/en/chips/common/#hold--stop-after-so-many-cycles) |
| `keepEnable`, `waveStart`, `keepStart`, `waveEnd`, `keepEnd` | — | [KEEP](/2686V-v4-Manual/en/chips/common/#keep--play-only-part-of-a-cycle) |

## Inside DUTY

| Key | Type | Range | Default |
| --- | --- | --- | ---: |
| `dutyMode` | integer | 0 – 1 (choice number) | 0 |
| `dutyPreset` | integer | 0 – 8 (choice number) | 0 |
| `dutyVar` | decimal | 0 – 0.5 | 0.5 |
| `dutyInvert` | boolean | false / true | false |
| `dutyFc` | boolean | false / true | false |
| `dutyFcFluc` | decimal | 0 – 1 | 0.2 |
| `dutyMoreFc` | boolean | false / true | false |
| `dutyMoreNes` | boolean | false / true | false |
| `dutyMoreSsg` | boolean | false / true | false |

## Inside TRIANGLE / SAW

| Key | Type | Range | Default |
| --- | --- | --- | ---: |
| `triKeyTrack` | boolean | false / true | true |
| `triFreq` | decimal | 0 – 8000 | 440 |
| `triPeak` | decimal | 0 – 1 | 0.5 |
| `triMoreFc` | boolean | false / true | false |

## Inside NOISE

| Key | Type | Range | Default |
| --- | --- | --- | ---: |
| `noiseMoreFc` | boolean | false / true | false |

In operator and channel files, all of these are held together in a nested block called `ssg`.

For where the files live, see [File formats and locations](/2686V-v4-Manual/en/files/format/).
