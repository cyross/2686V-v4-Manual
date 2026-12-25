---
title: ADPCM channel
description: The channel that plays one audio file like a sampler
sidebar:
  order: 12
---

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_adpcm.png" alt="ADPCM channel" style="width:600px;" />
	<figcaption>ADPCM channel</figcaption>
</figure>

ADPCM **loads one audio file and plays it like a sampler**. It stands for the ADPCM playback the YM2608B had.

Where RHYTHM lays short sounds across several pads, this one **plays a single sound chromatically from the keyboard**. It suits bringing in a voice or an ambience and roughing it up until it sounds like the hardware.

:::note[Called PCM on 86V]
On 86V, to match the 86, this channel is named **PCM** and its quality defaults to **4-bit PCM**. What it does and how you use it are unchanged.
:::

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_adpcm_86.png" alt="The PCM channel on 86V" style="width:600px;" />
	<figcaption>The PCM channel on 86V</figcaption>
</figure>

## How things are marked

| Mark | Meaning |
| --- | --- |
| **hardware** | Something the real chip had. It behaves as the hardware did |
| **ours** | An extension with no hardware equivalent |

## The sections on screen

### FORM — setting up the audio file

**Load** brings a file in. The loaded waveform is drawn on screen.

**Put LP.START / LP.END partway into the waveform** and only that part repeats while the key is down. It is how you get a sustained sound out of a short piece of material.

| Knob | What it does | Automation |
| --- | --- | --- |
| **LOOP** | Repeat the whole file | [`ADPCM_LOOP`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-loop) |
| **P.OFFSET** | Where playback starts (ms) | [`ADPCM_PCM_OFFSET`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pcm-offset) |
| **P.RATIO** | How fast it plays | [`ADPCM_PCM_RATIO`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pcm-ratio) |
| **Tone mode** | Play the cut-out range as one cycle of a tone (see below) | [`ADPCM_PCM_TONE`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pcm-tone) |
| **Fit** | How tone mode fits long material into one cycle. 7 ways | [`ADPCM_PCM_TONE_FIT`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pcm-tone-fit) |
| **1 sec mode** | Fit the cut-out range into a one-second sound before playing it (see below) | [`ADPCM_PCM_ONE_SEC`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pcm-one-sec) |
| **If longer** | How a range longer than one second is fitted: Decimate / Slice | [`ADPCM_PCM_ONE_SEC_LONG`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pcm-one-sec-long) |
| **If shorter** | How a range shorter than one second is fitted: Stretch / Repeat / Silence | [`ADPCM_PCM_ONE_SEC_SHORT`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pcm-one-sec-short) |
| **Loop Point Enable** | Set the range that repeats | [`ADPCM_LOOPPOINT_EN`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-looppoint-en) |
| **LP.START / LP.END** | That range, as a position from 0.0 to 1.0 of the whole | [`ADPCM_LOOPPOINT_ST`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-looppoint-st) |

#### Tone mode

With **Tone mode** on, the range cut out by P.OFFSET / P.RATIO is taken as **one tone (one cycle)** and
repeated at the pitch of the key (**original**, from 4.5.0): 440 times a second for a 440 Hz key. Off by
default.

**Fit** decides how material too long for one cycle is made to fit.

| Fit | What it does | Good for |
| --- | --- | --- |
| **Decimate** (default) | Shrinks the whole range into one cycle | Short waveforms |
| **Slice** | Keeps the material's speed and uses only as much from the start as fits in one cycle | Material whose opening texture you want |
| **Compress (mean)** | Takes the mean while shrinking. Rounder | Noisy material |
| **Compress (median)** | Takes the median while shrinking. Keeps more of the core than the mean | Material with spiky noise |
| **Peak** | Takes the largest value while shrinking. Bright and rough | Material with a strong attack |
| **Cycle average** | Finds the cycles in the material, stacks them and averages | Sustained sounds such as voice and strings |
| **Harmonics** | Measures the strength of the overtones and rebuilds the wave from sines. No aliasing noise | Pitched sounds |

- On material with no cycle to find (drums and so on), Cycle average works the same as Compress (mean)
- The five from Compress (mean) down have their waveform built ahead of time. Moving P.OFFSET and so on
  while a note plays takes effect from the next note
- In the cases below the waveform is built when the key is pressed, so **the sound may break up**.
  Longer material makes this more likely
  - Right after changing the material or the settings
  - While PARAM ENV, automation or the like is moving P.OFFSET or P.RATIO
- While tone mode is on, the loop settings (**LOOP** included) and **1 sec mode** are unavailable

#### 1 sec mode

Turn on **1 sec mode** and the range cut out by P.OFFSET / P.RATIO is first fitted into a sound one second long, which is then played (**original**). Material of different lengths can be evened out into sounds of the same length. Off by default.

The playback speed is set by the key as usual. At C3 it lasts exactly one second; higher keys make it shorter and lower keys longer.

Use **If longer** for a range longer than one second and **If shorter** for one shorter than a second.

| Fit | What it does |
| --- | --- |
| **Decimate** (if longer, default) | Picks samples at intervals and shrinks the whole range into one second |
| **Slice** (if longer) | Uses just the first second |
| **Stretch** (if shorter, default) | Stretches the whole range to one second |
| **Repeat** (if shorter) | Goes back to the start when it reaches the end of the range |
| **Silence** (if shorter) | Stays silent from the end of the range up to one second |

While 1 sec mode is on, **Loop Point Enable**, **LP.START / LP.END** and **CNT** are unavailable (drawn faded). **LOOP** still works and repeats the fitted one-second sound. While **Tone mode** is on, 1 sec mode and its fit settings are unavailable (tone mode takes priority).

### OPTIONAL

Grit can be mixed into the loaded sound (**ours**).

| Knob | What it does | Automation |
| --- | --- | --- |
| **T.LEVEL** | How much of the loaded sound | [`ADPCM_TONE`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-tone) |
| **N.LEVEL** | How much of the grit | [`ADPCM_NOISE`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-noise) |
| **N.FREQ** | How high the grit sits | [`ADPCM_NOISEFREQ`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-noisefreq) |
| **TONE: Use VALUE** | Multiply the played pitch by a ratio set with T.VALUE | [`ADPCM_TONE_VALUE_ON`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-tone-value-on) |
| **T.VALUE** | The chip's tone value To (0–4095). The ratio is 47 ÷ To (1× at the default 47) | [`ADPCM_TONE_VALUE`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-tone-value) |
| **NOISE: Use VALUE** | Set the grit's pitch with N.VALUE instead of N.FREQ | [`ADPCM_NOISE_VALUE_ON`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-noise-value-on) |
| **N.VALUE** | The chip's noise value Tn (0–31): 667000 ÷ (32 × Tn) Hz | [`ADPCM_NOISE_VALUE`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-noise-value) |
| **MIX** | Blend of the two | [`ADPCM_NOISEMIX`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-noisemix) |

### PAN

| Knob | What it does | Automation |
| --- | --- | --- |
| **PAN** | Position. 0 is left, 0.5 centre, 1 right | [`ADPCM_PAN`](/2686V-v4-Manual/en/reference/automation/adpcm/#adpcm-pan) |

### FIX — holding the pitch

Ignores the pitch of the key and sounds at a set pitch. Use it when a sound should come out the same whatever key is pressed, the way a drum does.

For the knobs, see [FIX](/2686V-v4-Manual/en/chips/common/#fix).

## Shared sections

The following do not belong to any one chip. They are all described under
[Shared sections](/2686V-v4-Manual/en/chips/common/).

| Section | What it does |
| --- | --- |
| [**QUALITY(PCM)**](/2686V-v4-Manual/en/chips/common/#qualitypcm) | Bit depth, storage scheme, sample rate, and how the gaps are filled on the way back |
| [**ENVELOPE**](/2686V-v4-Manual/en/chips/common/#envelope) | [AMP ENV](/2686V-v4-Manual/en/chips/common/#amp-env) / [SSG HW AMP ENV](/2686V-v4-Manual/en/chips/common/#ssg-hw-amp-env) / [SSG SW AMP ENV\[256\]](/2686V-v4-Manual/en/chips/common/#ssg-sw-amp-env256) / [PITCH ENV](/2686V-v4-Manual/en/chips/common/#pitch-env) / [SSG HW PITCH ENV](/2686V-v4-Manual/en/chips/common/#ssg-hw-pitch-env) / [SSG SW PITCH ENV\[256\]](/2686V-v4-Manual/en/chips/common/#ssg-sw-pitch-env256) |
| [**WT PITCH MOD**](/2686V-v4-Manual/en/chips/common/#wt-pitch-mod) | Pitch modulation from wavetable memory |
| [**WT AMP MOD**](/2686V-v4-Manual/en/chips/common/#wt-amp-mod) | Level modulation from wavetable memory |
| [**LFO**](/2686V-v4-Manual/en/chips/common/#lfo) | Wobbles level and pitch at a steady rate |
| [**MUL/DET**](/2686V-v4-Manual/en/chips/common/#muldet) | Shifts the pitch |
| [**UNISON/HARMONY**](/2686V-v4-Manual/en/chips/common/#unisonharmony) | Stacks copies of the note to thicken it |
| [**UTILITY**](/2686V-v4-Manual/en/chips/common/#utility) | Reading and writing parameters |

## The bundled presets

`M-M-Pro` includes an example that builds speech out of the rhythm channel and ADPCM together.

For how it may be used, see [License](/2686V-v4-Manual/en/reference/license/).

## Automation

The full list of what ADPCM exposes to the DAW is under
[ADPCM automation](/2686V-v4-Manual/en/reference/automation/adpcm/), with IDs, types, ranges and
defaults.
