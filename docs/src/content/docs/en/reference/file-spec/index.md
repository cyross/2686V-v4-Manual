---
title: Overview
description: What is inside each file
sidebar:
  order: 0
---

What is inside the files the plugins read and write. They are text, so you can
edit them by hand or generate them from a script.

## The shape they all share

Every parameter file is wrapped the same way.

```json
{
  "format": "<the kind's name>",
  "version": 1,
  "values": { ... }
}
```

The reader checks `format` at the root and **will not open a file that does not
match**. Getting the keys right is not enough — without this marker, nothing
happens at all.

What sits under `values` differs by kind. **Anything you leave out keeps its
current value** — it is not reset to the default — so a file that carries only
the parts you need is perfectly valid.

The saved form can be `JSON` or `YAML`, chosen in the settings. The contents
are laid out the same either way.

## One file per knob group

| File | What it holds |
| --- | --- |
| [`.ampEnv.json`](/2686V-v4-Manual/en/reference/file-spec/ampenv/) | Level envelope |
| [`.pitchEnv.json`](/2686V-v4-Manual/en/reference/file-spec/pitchenv/) | Pitch envelope |
| [`.ssgHwEnv.json`](/2686V-v4-Manual/en/reference/file-spec/ssghwenv/) | SSG hardware level envelope |
| [`.ssgHwPEnv.json`](/2686V-v4-Manual/en/reference/file-spec/ssghwpenv/) | SSG hardware pitch envelope |
| [`.ssgSwEnv.json`](/2686V-v4-Manual/en/reference/file-spec/ssgswenv/) | SSG software envelope (6 taps; 3.6.3 and earlier; load only) |
| [`.ssgSwEnv256.json`](/2686V-v4-Manual/en/reference/file-spec/ssgswenv256/) | SSG software level envelope (256 steps) |
| [`.ssgSwPEnv256.json`](/2686V-v4-Manual/en/reference/file-spec/ssgswpenv256/) | SSG software pitch envelope (256 steps) |
| [`.ssgSwEnv11.json`](/2686V-v4-Manual/en/reference/file-spec/ssgswenv11/) | The same, with 11 taps (3.6.3 and earlier; load only) |
| [`.ssgSwPEnv11.json`](/2686V-v4-Manual/en/reference/file-spec/ssgswpenv11/) | SSG software pitch envelope (11 taps; 3.6.3 and earlier; load only) |
| [`.wtmod.json`](/2686V-v4-Manual/en/reference/file-spec/wtmod/) | Pitch modulation from wavetable memory |
| [`.wtampmod.json`](/2686V-v4-Manual/en/reference/file-spec/wtampmod/) | Level modulation from wavetable memory |
| [`.detune.json`](/2686V-v4-Manual/en/reference/file-spec/detune/) | Multiple and detune |
| [`.unison.json`](/2686V-v4-Manual/en/reference/file-spec/unison/) | Unison and harmony |
| [`.quality.json`](/2686V-v4-Manual/en/reference/file-spec/quality/) | Quality |
| [`.pcmQuality.json`](/2686V-v4-Manual/en/reference/file-spec/pcmquality/) | PCM quality |
| [`.pcmPlay.json`](/2686V-v4-Manual/en/reference/file-spec/pcmplay/) | PCM playback position |
| [`.toneNoise.json`](/2686V-v4-Manual/en/reference/file-spec/tonenoise/) | Tone and noise |
| [`.lfoOpzx7.json`](/2686V-v4-Manual/en/reference/file-spec/lfoopzx7/) | LFO (shared) |
| [`.opnaHwLfo.json`](/2686V-v4-Manual/en/reference/file-spec/opnahwlfo/) | OPNA hardware LFO |
| [`.lfoN88.json`](/2686V-v4-Manual/en/reference/file-spec/lfon88/) | N88 LFO |
| [`.lfoOpm.json`](/2686V-v4-Manual/en/reference/file-spec/lfoopm/) | OPM LFO |
| [`.lfoOpl.json`](/2686V-v4-Manual/en/reference/file-spec/lfoopl/) | OPL LFO |
| [`.midiParam.json`](/2686V-v4-Manual/en/reference/file-spec/midiparam/) | MIDI settings (from 4.5.0) |
| [`.algmatrix.json`](/2686V-v4-Manual/en/reference/file-spec/algmatrix/) | Algorithm matrix (from 4.5.0) |
| [`.ssgDuty.json` and others](/2686V-v4-Manual/en/reference/file-spec/ssgwave/) | An operator's PSG/SSG waves (from 4.5.0) |

## Channel files

| File | What it holds |
| --- | --- |
| [`.param.opna.json`](/2686V-v4-Manual/en/reference/file-spec/param-opna/) | OPNA channel |
| [`.param.opn.json`](/2686V-v4-Manual/en/reference/file-spec/param-opn/) | OPN channel |
| [`.param.opl.json`](/2686V-v4-Manual/en/reference/file-spec/param-opl/) | OPL channel |
| [`.param.opl3.json`](/2686V-v4-Manual/en/reference/file-spec/param-opl3/) | OPL3 channel |
| [`.param.opm.json`](/2686V-v4-Manual/en/reference/file-spec/param-opm/) | OPM channel |
| [`.param.opzx7s.json`](/2686V-v4-Manual/en/reference/file-spec/param-opzx7s/) | OPZX7 channel |
| [`.param.op24.json`](/2686V-v4-Manual/en/reference/file-spec/param-opzx7s/) | OP24 channel (the same shape as OPZX7, from 4.5.0) |
| [`.param.ssg.json`](/2686V-v4-Manual/en/reference/file-spec/param-ssg/) | SSG channel |
| [`.param.wt.json`](/2686V-v4-Manual/en/reference/file-spec/param-wt/) | Wavetable channel |
| [`.param.wt2.json`](/2686V-v4-Manual/en/reference/file-spec/param-wt2/) | Wavetable 2 channel |
| [`.param.wtplus.json`](/2686V-v4-Manual/en/reference/file-spec/param-wtplus/) | Wavetable+ channel |
| [`.param.beep.json`](/2686V-v4-Manual/en/reference/file-spec/param-beep/) | BEEP channel |
| [`.param.adpcm.json`](/2686V-v4-Manual/en/reference/file-spec/param-adpcm/) | ADPCM channel |
| [`.param.adpcmplus.json`](/2686V-v4-Manual/en/reference/file-spec/param-adpcmplus/) | ADPCM+ channel |
| [`.param.rhythm.json`](/2686V-v4-Manual/en/reference/file-spec/param-rhythm/) | Rhythm channel |
| [`.param.<chip>.op.json`](/2686V-v4-Manual/en/reference/file-spec/param-op/) | A single operator |

## The rest

| File | What it holds |
| --- | --- |
| [`.2fx.json`](/2686V-v4-Manual/en/reference/file-spec/2fx/) | Effect settings |
| [`.fxo.json`](/2686V-v4-Manual/en/reference/file-spec/fxo/) | Effect order |
| [`curve_*.json`](/2686V-v4-Manual/en/reference/file-spec/curve/) | Curves |
| [`.ccolor.json`](/2686V-v4-Manual/en/reference/file-spec/ccolor/) | Interface colours |
| [Presets](/2686V-v4-Manual/en/reference/file-spec/preset/) | The state of the whole plugin |
| [`.wt` / `.wt2`](/2686V-v4-Manual/en/reference/file-spec/wave/) | Wavetable (text) |

For where the files live, see [File formats and locations](/2686V-v4-Manual/en/files/format/).

## Section labels

A section's file also holds [its label](/2686V-v4-Manual/en/guide/screen/#labels-that-remember-a-file) and the name of the last file loaded or saved (from 4.5.0),
under `values` with these keys.

| Key | Type | What it holds |
| --- | --- | --- |
| `CATEGORY_(section)_LABEL` | string | The section's label, up to 64 characters |
| `CATEGORY_(section)_FILENAME` | string | The file name, extension included |

The section's name is its heading in capitals, with anything other than letters and digits replaced by `_`.

| Heading | Key |
| --- | --- |
| AMP ENV | `CATEGORY_AMP_ENV_LABEL` |
| SSG SW AMP ENV[256] | `CATEGORY_SSG_SW_AMP_ENV_256_LABEL` |

Channel and operator files hold the same keys for the sections that have a label. When a file has none,
a section's file uses its file name as the label, and a channel or operator file leaves it empty.
