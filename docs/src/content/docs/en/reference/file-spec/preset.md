---
title: Presets
description: What is inside .2686v.json and its kin
sidebar:
  order: 54
---

The state of the whole plugin. Beyond the channel settings it holds which
channel is selected, the effects, the curves, and where the audio files are.

| Plugin | Extension |
| --- | --- |
| 2686V | `.2686v.json` |
| 2686VLight | `.2686vl.json` |
| 26V | `.26v.json` |
| 86V | `.86v.json` |
| OPZX7S | `.opzx7s.json` |
| OP24V | `.op24v.json` |

The `format` is always `preset` and the version is `1`. The extensions differ,
so one `Presets` folder can hold them all and each plugin still lists only its
own.

## Shape

```json
{
  "format": "preset",
  "version": 1,
  "values": {
    "meta": {
      "presetName": "My Sound",
      "presetAuthor": "",
      "presetVersion": "1.0.0",
      "presetComment": "",
      "presetGenre": "",
      "activeModeName": "OPNA",
      "pluginVersion": "3.0.0",
      "adpcmPath": "",
      "rhythmPath0": ""
    },
    "params": {
      "MODE": "0",
      "OPNA_ALG": "4"
    }
  }
}
```

## meta

Holds the heading information and where the audio files are.

| Key | What it holds |
| --- | --- |
| `presetName` / `presetAuthor` / `presetVersion` | Name, author, version |
| `presetComment` / `presetGenre` | Comment and genre |
| `activeModeName` | The channel name at the time of saving |
| `pluginVersion` | The version of the plugin that saved it |
| `adpcmPath` | The ADPCM audio file |
| `rhythmPath0` – `rhythmPath7` | The audio file on each rhythm pad |
| `opzx7PcmPath0` – / `opzx7WtPath0` – / `opzx7Wt2Path0` – | The wave on each OPZX7 operator |
| `wtPlusWavePath0` – | The wave in each WT+ slot |

**Locations are written relative to the `Samples` folder (the `Wavetable`
folder for waves).** An absolute path is used as it stands, so a preset someone
else made will sound as intended as long as you put the material underneath that
folder.

From 3.6.3 you can make the base **the folder the preset file is in** instead:
choose "File's folder" in **REL.PATH** under a channel's UTILITY. Use it when you
hand out a preset together with its material in one folder. When reading, the
other base is tried too, so files written either way still load.

## params

**The automation names are used as the keys**, with the values held as text.
Names, types and ranges are in the
[automation reference](/2686V-v4-Manual/en/reference/automation/).

**Any parameter you leave out keeps its current value.** A preset can carry only
the channels you actually use. Names of channels a plugin does not have are
skipped, so a preset made on 2686V can be loaded on 26V.

## Labels

[Labels](/2686V-v4-Manual/en/guide/screen/#labels--names-to-tell-things-apart) (from 4.5.0) cannot be automated, so they are not in `params`. They are in the `nodes`
list, in the entry whose `type` is `NAME_LABEL`.

```json
"nodes": [
  {
    "type": "NAME_LABEL",
    "attributes": {
      "OPNA_OP0": "Lead",
      "RHYTHM_PAD0": "Kick"
    }
  }
]
```

| Key | What it names |
| --- | --- |
| `OPNA_OP0` and so on | Operators (numbered from 0) |
| `RHYTHM_PAD0` – | RHYTHM pads |
| `WTPLUS_SLOT0` – | WT+ slots |
| `ADPCMP_SLOT0` – | ADPCM+ slots |
| `…_WAVE0` – | The waves of WT PITCH MOD and WT AMP MOD |
| `WT_WT_CUSTOM_LABEL`, `WT2_WT_CUSTOM_LABEL` | Wave memory |
| `FX_EFFECT_LABEL`, `FX_FX_ORDER_LABEL` | Effects and the FX order |
| `OPNA_CATEGORY_AMP_ENV_LABEL` and so on | A channel's sections ([how the keys are named](/2686V-v4-Manual/en/reference/file-spec/#section-labels)) |
| `OPNA_OP0_CATEGORY_AMP_ENV_LABEL` and so on | The sections of an operator or pad |

The last four also store the file name, under the same key with `_FILENAME` in place of `_LABEL`.

Ones that still have their first name are not written.

[Channel labels](/2686V-v4-Manual/en/guide/screen/#channel-labels) go in a separate entry whose `type` is `CHANNEL_LABEL`. The key is the name of the channel.

```json
{
  "type": "CHANNEL_LABEL",
  "attributes": {
    "OPNA": "Brass",
    "RHYTHM": "Live Kit"
  }
}
```

:::note[Presets from before 3.0.0]
They used to be XML. Reading them is still supported, so anything you built up
still works. Writing only produces the new form. See
[converting the old format](/2686V-v4-Manual/en/files/convert/).
:::

For where the files live, see [File formats and locations](/2686V-v4-Manual/en/files/format/).
