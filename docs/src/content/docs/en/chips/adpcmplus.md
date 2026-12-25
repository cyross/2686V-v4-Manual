---
title: ADPCM+ channel
description: The channel that lines up 32 audio files and switches between them
sidebar:
  order: 13
---

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_adpcmp.png" alt="ADPCM+ channel" style="width:600px;" />
	<figcaption>ADPCM+ channel</figcaption>
</figure>

ADPCM+ is for **loading up to 32 audio files and switching between them while you play**. It is new in 3.3.0.

Where ADPCM plays one piece of material across the keyboard, ADPCM+ **picks one out of a row and plays that.** Think of it as what [WT+](/2686V-v4-Manual/en/chips/wtplus/) does for wavetable memory, moved over to PCM.

The big difference from ADPCM is that **the sound shaping is split per file.** FORM, OPTIONAL and PAN are held separately for each of the 32 slots, so switching material switches how it is played as well.

:::note[This channel is ours]
Nothing on the hardware corresponds to it directly. It packages up, in a form that is easy to work with, what the sound drivers of the day did when they swapped the ADPCM read position mid-performance to change the tone.
:::

:::tip[Acknowledgement]
This channel was added after taking inspiration from [a post](https://x.com/yuzokoshiro/status/2098008081573855457) by Yuzo Koshiro. It was a tremendous help. Thank you for so generously sharing your knowledge.
:::

## How to read this page

| Mark | Meaning |
| --- | --- |
| **Hardware** | A feature the real chip has. It behaves as the chip did |
| **Ours** | An extension of our own that the hardware does not have |

## How the screen is split

The screen is in two groups.

| Group | What is in it |
| --- | --- |
| **ADPCM+ channel settings** | Everything that applies to the whole channel: level, envelopes, LFO, QUALITY |
| **PCM settings** | Everything held per file: FORM, OPTIONAL, PAN |

The **PCM settings** group on the right is the heart of this channel.

## PCM settings — per-file settings

### SLOT and TARGET

The two knobs at the top of the group have clearly different jobs.

| Knob | What it does | Automation |
| --- | --- | --- |
| **SLOT** | Which PCM **sounds**. 0–31 | [`ADPCMP_SLOT`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot) |
| **TARGET** | Which PCM is **shown on screen**. 0–31 | — |

**SLOT affects the sound.** It is an automation target, so you can draw the material changes against time in the DAW.

**TARGET does not affect the sound.** It only decides whose values the FORM, OPTIONAL and PAN below are showing, so you can edit one PCM while a different one is sounding.

:::tip[They sit where they cannot be folded away]
SLOT and TARGET are outside the collapsible sections. They govern everything below them, so if they folded out of sight you could no longer pick a slot.
:::

The field below SLOT and TARGET gives the TARGET PCM a [label](/2686V-v4-Manual/en/guide/screen/#labels--names-to-tell-things-apart) (from 4.5.0).

### FORM — the audio file

**Load** reads a file into the slot TARGET is pointing at. **X** empties that slot.

Loaded material is shown two ways.

- **The single view on top** draws the TARGET slot over the range that P.OFFSET and P.RATIO cut out. When Loop Point is in use, its positions appear as vertical lines.
- **The 32 below** are the material itself, laid out in a grid, so you can see at a glance what is in which slot. The one with a **border** is TARGET; the one with a **coloured background** is SLOT.

The four knobs that follow mix grit into the loaded sound (**ours**).

| Knob | What it does | Automation |
| --- | --- | --- |
| **T.LEVEL** | How much of the loaded sound | [`ADPCMP_SLOT[0-31]_TONE`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-tone) |
| **N.LEVEL** | How much grit | [`ADPCMP_SLOT[0-31]_NOISE`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-noise) |
| **N.FREQ** | How high the grit sits | [`ADPCMP_SLOT[0-31]_NOISEFREQ`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-noisefreq) |
| **TONE: Use VALUE** | Multiply the played pitch by a ratio set with T.VALUE | [`ADPCMP_SLOT[0-31]_TONE_VALUE_ON`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-tone-value-on) |
| **T.VALUE** | The chip's tone value To (0–4095). The ratio is 47 ÷ To (1× at the default 47) | [`ADPCMP_SLOT[0-31]_TONE_VALUE`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-tone-value) |
| **NOISE: Use VALUE** | Set the grit's pitch with N.VALUE instead of N.FREQ | [`ADPCMP_SLOT[0-31]_NOISE_VALUE_ON`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-noise-value-on) |
| **N.VALUE** | The chip's noise value Tn (0–31): 667000 ÷ (32 × Tn) Hz | [`ADPCMP_SLOT[0-31]_NOISE_VALUE`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-noise-value) |
| **MIX** | The balance between the two | [`ADPCMP_SLOT[0-31]_NOISEMIX`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-noisemix) |

### OPTIONAL — how it is played

**Put LP.START and LP.END partway into the wave** and only that stretch repeats while the key is held, so a short piece of material can become a sustaining sound.

| Knob | What it does | Automation |
| --- | --- | --- |
| **SPEED** | Multiplier on the playback rate | [`ADPCMP_SLOT[0-31]_SPEED`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-speed) |
| **CNT** | How many times to go round LP.START–LP.END before moving on. 0 means forever | [`ADPCMP_SLOT[0-31]_LOOPPOINT_CNT`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-looppoint-cnt) |
| **P.OFFSET** | Where to start, in milliseconds | [`ADPCMP_SLOT[0-31]_PCM_OFFSET`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pcm-offset) |
| **P.RATIO** | How much of the remaining length to play | [`ADPCMP_SLOT[0-31]_PCM_RATIO`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pcm-ratio) |
| **Tone mode** | Play the cut-out range as one cycle of a tone (see below) | [`ADPCMP_SLOT[0-31]_PCM_TONE`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pcm-tone) |
| **Fit** | How tone mode fits long material into one cycle. 7 ways | [`ADPCMP_SLOT[0-31]_PCM_TONE_FIT`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pcm-tone-fit) |
| **1 sec mode** | Fit the cut-out range into a one-second sound before playing it (see below) | [`ADPCMP_SLOT[0-31]_PCM_ONE_SEC`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pcm-one-sec) |
| **If longer** | How a range longer than one second is fitted: Decimate / Slice | [`ADPCMP_SLOT[0-31]_PCM_ONE_SEC_LONG`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pcm-one-sec-long) |
| **If shorter** | How a range shorter than one second is fitted: Stretch / Repeat / Silence | [`ADPCMP_SLOT[0-31]_PCM_ONE_SEC_SHORT`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pcm-one-sec-short) |
| **LOOP** | Repeat the whole file | [`ADPCMP_SLOT[0-31]_LOOP`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-loop) |
| **Loop Point Enable** | Set the stretch that repeats | [`ADPCMP_SLOT[0-31]_LOOPPOINT_EN`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-looppoint-en) |
| **LP.START / LP.END** | That stretch, as 0.0–1.0 across the whole | [`ADPCMP_SLOT[0-31]_LOOPPOINT_ST`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-looppoint-st) |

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

### PAN

| Knob | What it does | Automation |
| --- | --- | --- |
| **PAN** | Position. 0 is left, 0.5 centre, 1 right | [`ADPCMP_SLOT[0-31]_PAN`](/2686V-v4-Manual/en/reference/automation/adpcmplus/#adpcmp-slot-0-31-pan) |

Since it is held per file, **you can spread a row of PCMs across the stereo field as they are.**

## Whole-channel settings

### FIX — a fixed pitch

Ignores the pitch of the key and plays at a set height. Use it when every key should sound at the same pitch, as with percussion.

The knobs are described under [FIX](/2686V-v4-Manual/en/chips/common/#fix).

### QUALITY(PCM)

Bit depth, encoding and sample rate are **one setting for the whole channel**. They correspond to the chip side of the hardware, so they are not split per file.

## One way to use it

:::tip[Switching through a row of material]

1. Load the same instrument at different strengths, softest first
2. Move SLOT with automation
3. Within a single note, only the attack changes

Vary P.OFFSET and PAN per slot as well and the switch reads differently again.
:::

## Shared sections

The following do not depend on the chip. Each is described in full under [shared sections](/2686V-v4-Manual/en/chips/common/).

| Section | What it does |
| --- | --- |
| [**QUALITY(PCM)**](/2686V-v4-Manual/en/chips/common/#qualitypcm) | Bit depth, encoding and sample rate, plus the interpolation on read-back |
| [**ENVELOPE**](/2686V-v4-Manual/en/chips/common/#envelope) | [AMP ENV](/2686V-v4-Manual/en/chips/common/#amp-env) / [SSG HW AMP ENV](/2686V-v4-Manual/en/chips/common/#ssg-hw-amp-env) / [SSG SW AMP ENV\[256\]](/2686V-v4-Manual/en/chips/common/#ssg-sw-amp-env256) / [PITCH ENV](/2686V-v4-Manual/en/chips/common/#pitch-env) / [SSG HW PITCH ENV](/2686V-v4-Manual/en/chips/common/#ssg-hw-pitch-env) / [SSG SW PITCH ENV\[256\]](/2686V-v4-Manual/en/chips/common/#ssg-sw-pitch-env256) |
| [**WT PITCH MOD**](/2686V-v4-Manual/en/chips/common/#wt-pitch-mod) | Pitch modulation from wavetable memory |
| [**WT AMP MOD**](/2686V-v4-Manual/en/chips/common/#wt-amp-mod) | Level modulation from wavetable memory |
| [**LFO**](/2686V-v4-Manual/en/chips/common/#lfo) | Sway the level and pitch periodically |
| [**MUL/DET**](/2686V-v4-Manual/en/chips/common/#muldet) | Shift the pitch |
| [**UNISON/HARMONY**](/2686V-v4-Manual/en/chips/common/#unisonharmony) | Stack the same note to thicken it |
| [**UTILITY**](/2686V-v4-Manual/en/chips/common/#utility) | Read and write parameters |

For the detail on QUALITY, see the [reference](/2686V-v4-Manual/en/reference/lists-quality/).

## About the files

The channel parameter file is `.param.adpcmplus`. It holds **all 32 sets of settings, and where each of them reads its file from**. It is a different kind from ADPCM's `.param.adpcm`, so the two cannot be confused.

The material itself does not go into the file. Only its location is remembered, and it is read back from there. See [file structure](/2686V-v4-Manual/en/files/format/) for the detail.

## Related pages

- [ADPCM](/2686V-v4-Manual/en/chips/adpcm/) — plays one piece of material
- [WT+](/2686V-v4-Manual/en/chips/wtplus/) — the same idea for wavetable memory
- [RHYTHM](/2686V-v4-Manual/en/chips/rhythm/) — assigns material to keys and plays several at once

## Automation

The full list of parameters ADPCM+ exposes to the DAW is at [ADPCM+ automation](/2686V-v4-Manual/en/reference/automation/adpcmplus/), with ID, type, range and default.
