---
title: OPZX7S channel
description: An eight-operator FM channel of our own, taking the best of OPZ, OPX, MA-7 and OPS
sidebar:
  order: 6
---

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_opzx7s.png" alt="OPZX7S channel" style="width:600px;" />
	<figcaption>OPZX7S channel</figcaption>
</figure>

OPZX7S is **a channel of our own — no such chip ever existed**. It takes what is good from the FM sections of the OPZ, the OPX, the MA-7 and the OPS, and adds extensions of ours on top.

It is **the most open-ended** channel in the series, and the dedicated [OPZX7S](/2686V-v4-Manual/en/plugins/compare/) plugin narrows itself down to this one alone.

:::note[Not a recreation of any real chip]
A good deal about the chips it draws on is still not known — the OPX especially — so **a 100% recreation is not possible.** What could be reproduced is reproduced; the rest is built as close as we could get.
:::

## Operators and algorithms

| Item | |
| --- | --- |
| Operators | **up to 8** |
| Algorithms | Pick from OPX / OPZ / MA-7 / OPS, plus 1OP–8OP of our own |
| Feedback | **independent per operator** (a real number, -8.0 to 8.0) |

Feedback set **per operator, as a real number** is something none of the chips it draws on could do. Negative values are allowed too.

For the details, see [the reference](/2686V-v4-Manual/en/reference/lists-algorithm/#opzx7s).

### The algorithm matrix

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/alg_matrix_edit.png" alt="The algorithm matrix edit dialog" style="width:460px;" />
	<figcaption>The edit dialog: the matrix on the left, the operator diagram on the right (nothing connected yet)</figcaption>
</figure>

Instead of picking a fixed algorithm, **you can wire the modulation and feedback paths yourself with checkboxes.**

- From 1OP to 8OP, say directly which operator reaches which
- Routings no real specification would allow are available

Press "**Edit**" below the operator diagram to open the grid in a dialog (from 4.5.0). Changes are heard at
once. **Esc** or a click outside closes it.

The routing grid (modulation and output) and the feedback grid are shown one at a
time; switch between them with **ROUTING / FEEDBACK** at the top (since 3.6.3). Which
one is showing is not saved.

Hover over a cell to see the operators it connects, such as "1: Lead -> 2: Bass" (from 4.5.0). The names
are [labels](/2686V-v4-Manual/en/guide/screen/#labels--names-to-tell-things-apart); an operator without one shows only its number. The OUT row shows
"1: Lead -> OUT". Hovering over an operator in the diagram shows its number and label too.

The buttons below the grid switch many boxes at once (from 4.5.0).

| Button | What it does |
| --- | --- |
| **Clear All** | Clears ROUTING and FEEDBACK |
| **Clear ROUTING** | Clears ROUTING (OUT included) |
| **Clear FEEDBACK** | Clears FEEDBACK |
| **Clear Carriers** | Clears OUT |
| **Clear Modulators** | Clears ROUTING except OUT |
| **FB to Self** | Makes every operator feed back into itself |
| **FB on MOD Heads Only** | Makes only the operators at the head of a modulation chain feed back into themselves |

Connections that no longer reach the output are cleared for you. Clearing every OUT clears the modulation
and the feedback too.

The algorithm diagram is drawn on screen as you work, so you can see the wiring you just built. Its height
follows the number of stages connected (from 4.5.0). Drag the handle at the bottom for a height of your own;
"**Auto Height**", or a double-click on the handle, puts it back.

The routing and the FB amounts can be written to and read from `.algmatrix.json` with **[EX]ALG/FB** and
**[IM]ALG/FB** in UTILITY (from 4.5.0). They can be exchanged with [OP24](/2686V-v4-Manual/en/chips/op24/) too.

## The sections on screen

### ALGORITHM / FEEDBACK

Choosing the algorithm, the matrix, and the feedback on each operator.

| Knob | What it does | Automation |
| --- | --- | --- |
| **Mode** | Use a built-in algorithm, or build one in the matrix (not exposed to automation) | — |
| **ALG** | Built-in algorithms. 130 of them | [`OPZX7_ALG`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-alg) |
| **FB.TARGET** | Which operator the **FB** below points at (not exposed to automation) | — |
| **FB** | Feedback, **per operator**. Negative values allowed (**ours**) | [`OPZX7_FB[1-8]`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-fb-1-8) |

### WAVE SHAPE

**The heart of this channel.** Picks the waveform an operator puts out.

| Kind | What it is |
| --- | --- |
| Built-in waves | The MA-7 and OPZ waves, plus ours |
| Audio files | Use a loaded sound as the wave (recreating the OPX) |
| Wavetable memory | `.wt` / `.wt2` files (recreating the MA-7) |
| PSG/SSG | Waves that sound the way the SSG channel does (**ours**, from 4.5.0) |

For audio files you can also set **where playback starts and how fast it runs**. The loaded wave is drawn on screen.

| Knob | What it does | Automation |
| --- | --- | --- |
| **WS** | The operator's waveform. 74 of them. 31 is PCM, 15 is `.wt`, 23 is `.wt2`, 73 is [PSG/SSG](#psgssg-waves) | [`OPZX7_OP[0-7]_WS`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ws) |
| **P.OFFSET** | Where the PCM starts (ms) | [`OPZX7_OP[0-7]_PCM_OFFSET`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-offset) |
| **P.RATIO** | How fast the PCM plays | [`OPZX7_OP[0-7]_PCM_RATIO`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-ratio) |
| **Fixed speed** | Play at the material's own speed whatever the key (see below) | [`OPZX7_OP[0-7]_PCM_FIXED_SPEED`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-fixed-speed) |
| **Tone mode** | Play the cut-out range as one cycle of a tone (see below) | [`OPZX7_OP[0-7]_PCM_TONE`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-tone) |
| **Fit** | How tone mode fits long material into one cycle. 7 ways | [`OPZX7_OP[0-7]_PCM_TONE_FIT`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-tone-fit) |
| **1 sec mode** | Fit the cut-out range into a one-second sound before playing it (see below) | [`OPZX7_OP[0-7]_PCM_ONE_SEC`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-one-sec) |
| **If longer** | How a range longer than one second is fitted: Decimate / Slice | [`OPZX7_OP[0-7]_PCM_ONE_SEC_LONG`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-one-sec-long) |
| **If shorter** | How a range shorter than one second is fitted: Stretch / Repeat / Silence | [`OPZX7_OP[0-7]_PCM_ONE_SEC_SHORT`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-pcm-one-sec-short) |
| **Loop Point Enable** | Use the PCM loop | [`OPZX7_OP[0-7]_LOOPPOINT_EN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-looppoint-en) |
| **LP.START / LP.END** | The looped range, as a position from 0.0 to 1.0 of the whole | [`OPZX7_OP[0-7]_LOOPPOINT_ST`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-looppoint-st) |

#### Fixed speed

With **Fixed speed** on, the material plays at its own speed whatever key is pressed (**original**, from
4.5.0). It works on carriers and modulators alike. **FIX** takes priority when it is on, and Fixed speed is
unavailable while **Tone mode** is on.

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
  Longer material, and more operators in tone mode, make this more likely
  - Right after changing the material or the settings
  - While PARAM ENV, automation or the like is moving P.OFFSET or P.RATIO
- While tone mode is on, the loop settings, **Fixed speed** and **1 sec mode** are unavailable

#### 1 sec mode

Turn on **1 sec mode** and the range cut out by P.OFFSET / P.RATIO is first fitted into a sound one second long, which is then played (**original**). Material of different lengths can be evened out into sounds of the same length. Off by default.

The playback speed is set by the key as usual. At C3 it goes round once a second, and higher keys go round faster. With **Fixed speed** on, every key goes round once a second.

Use **If longer** for a range longer than one second and **If shorter** for one shorter than a second.

| Fit | What it does |
| --- | --- |
| **Decimate** (if longer, default) | Picks samples at intervals and shrinks the whole range into one second |
| **Slice** (if longer) | Uses just the first second |
| **Stretch** (if shorter, default) | Stretches the whole range to one second |
| **Repeat** (if shorter) | Goes back to the start when it reaches the end of the range |
| **Silence** (if shorter) | Stays silent from the end of the range up to one second |

While 1 sec mode is on, **Loop Point Enable**, **LP.START / LP.END** and **CNT** are unavailable (drawn faded). While **Tone mode** is on, 1 sec mode and its fit settings are unavailable (tone mode takes priority).

#### PSG/SSG waves

Choose "**73 ★★ PSG/SSG**" in **WS** and the operator sounds with the same waves as the
[SSG channel](/2686V-v4-Manual/en/chips/ssg/): square, or triangle and saw, plus noise (**ours**, from 4.5.0). FM modulation
applies to it as well.

While it is chosen, these sections appear below WAVE SHAPE. Each operator has its own.

| Section | What it holds |
| --- | --- |
| **FORM** | The kind of wave, the amounts of tone and noise, how high the noise sits, and MIX |
| **OPTIONAL** | SPEED, and HOLD, which stops the wave |
| **DUTY** / **DUTY RATIO ENVELOPE** | The duty cycle and how it moves (when FORM is `0: Pulse`) |
| **TRIANGLE / SAW** / **PEAK RATIO ENVELOPE** | Where the peak sits and how it moves (when FORM is `1: Triangle / Saw`) |
| **NOISE** | More Real FC |

The knobs mean the same as on the [SSG channel](/2686V-v4-Manual/en/chips/ssg/). Right-click a section's heading to copy, paste,
load or save it. FORM files (`.toneNoise`) and envelope files (`.dutyEnv` / `.peakEnv`) can be exchanged with
the SSG channel.

### AMP ENV

The level envelope on each operator. It **follows the MA-7**, and can be switched over to real numbers. **KOR / XOF / Bypass / AL** of ours are here as well.

#### Switching Register Mode

**Register Mode** switches between the hardware's steps and setting seconds and levels directly. Either way the knobs keep the MA-7's names: **AR / DR / SL / SR / RR / TL**.

| Knob | What it does | Automation |
| --- | --- | --- |
| **Register Mode** | On for register steps, off for seconds and levels | [`OPZX7_OP[0-7]_R_EN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-r-en) |

#### Register Mode = on (register steps)

| Knob | What it does | Automation |
| --- | --- | --- |
| **AR** | Attack rate | [`OPZX7_OP[0-7]_R_AR`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-r-ar) |
| **DR** | Decay rate | [`OPZX7_OP[0-7]_R_D1R`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-r-d1r) |
| **SL** | Sustain level | [`OPZX7_OP[0-7]_R_D1L`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-r-d1l) |
| **SR** | Sustain rate | [`OPZX7_OP[0-7]_R_D2R`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-r-d2r) |
| **RR** | Release rate | [`OPZX7_OP[0-7]_R_RR`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-r-rr) |
| **TL** | Total level. **Higher makes it quieter** | [`OPZX7_OP[0-7]_R_TL`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-r-tl) |

#### Register Mode = off (seconds and levels)

| Knob | What it does | Automation |
| --- | --- | --- |
| **AR** | Time to rise (seconds) | [`OPZX7_OP[0-7]_AR`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ar) |
| **DR** | Time to decay (seconds) | [`OPZX7_OP[0-7]_D[1-2]R`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-d-1-2-r) |
| **SL** | Where it settles | [`OPZX7_OP[0-7]_D1L`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-d1l) |
| **SR** | Time it keeps falling while held (seconds) | [`OPZX7_OP[0-7]_D[1-2]R`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-d-1-2-r) |
| **RR** | Time of the tail (seconds) | [`OPZX7_OP[0-7]_RR`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-rr) |
| **TL** | Output level. **Higher makes it louder** | [`OPZX7_OP[0-7]_TL`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-tl) |

#### Used in either mode

| Knob | What it does | Automation |
| --- | --- | --- |
| **SUS** | Hold the sound on after key-off | [`OPZX7_OP[0-7]_SUS`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-sus) |
| **XOF** | Ignore RR and never decay (**ours**) | [`OPZX7_OP[0-7]_XOF`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-xof) |
| **KOR** | Hold the level for a set time after release (**ours**) | [`OPZX7_OP[0-7]_KOR`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-kor) |
| **USE AL** / **AL** | Make AL the level the attack climbs to (**ours**, from 4.5.0). "SHOW AL" brings them up | [`OPZX7_OP[0-7]_AL_EN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-al-en) / [`OPZX7_OP[0-7]_AL`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-al) |
| **Bypass** | Do not run this operator's level envelope (**ours**) | [`OPZX7_OP[0-7]_AMP_BYPASS`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-amp-bypass) |

AL runs from 0.0 to 1.0, and the envelope heads for SL from there. The speed of the rate does not change, so
the lower AL is, the sooner the attack ends.

### MUL / DET

**MUL** offers the MA-7's choices plus an extended version of the OPZ's MulRatio, with the ceiling raised a long way.

**DT** is the OPZ's DT / DT2 with **DT3** added, where you set the value freely.

This is [MUL/DET](/2686V-v4-Manual/en/chips/common/#muldet) placed on each operator.

| Knob | What it does | Automation |
| --- | --- | --- |
| **MUL** | Multiple. 22 steps | [`OPZX7_OP[0-7]_MUL`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-mul) |
| **MUL.RATE** | Set the multiple freely (**ours**) | [`OPZX7_OP[0-7]_MUL_RATIO`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-mul-ratio) |
| **DT1 / DT2 / DT3** | Detune. DT3 takes cents (**ours**) | [`OPZX7_OP[0-7]_DT`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-dt) |

### LFO

AM and PM take **their own rate and sync**, and the range of how far they reach is wide. It can be set **both per channel and per operator**, and shapes of ours are available.

### SSG HW ENV

The OPNA's SSG hardware envelope, usable here too, with our shapes and a settable range.

This is the SSG envelope applied per operator. The one that applies to the whole channel is [SSG HW AMP ENV](/2686V-v4-Manual/en/chips/common/#ssg-hw-amp-env).

| Knob | What it does | Automation |
| --- | --- | --- |
| **SSG.SHAPE** | Shape. Normal (off) plus eight | [`OPZX7_OP[0-7]_SE`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-se) |
| **FREQ** | How fast it repeats | [`OPZX7_OP[0-7]_SEFREQ`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-sefreq) |

### KEY SCALE

You can switch between the **MA-7 / OPZ / OPS** arrangements.

#### Picking the Mode

The MODE is set per operator. **Which knobs appear depends on it.**

| Knob | What it does | Automation |
| --- | --- | --- |
| **Enable** | Use key scaling | [`OPZX7_OP[0-7]_KS_EN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ks-en) |
| **MODE** | Which arrangement applies. MA-7 / OPZ / OPS | [`OPZX7_OP[0-7]_KS_MODE`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ks-mode) |

#### MODE = MA-7

| Knob | What it does | Automation |
| --- | --- | --- |
| **KSR** | Speed the envelope up as notes go higher | [`OPZX7_OP[0-7]_KSR`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ksr) |
| **KSL** | How much the level drops as notes go higher. OFF / 1.5 / 3.0 / 6.0 dB/oct | [`OPZX7_OP[0-7]_KSL`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ksl) |

#### MODE = OPZ

| Knob | What it does | Automation |
| --- | --- | --- |
| **KSR** | Speed the envelope up as notes go higher | [`OPZX7_OP[0-7]_KSR_OPZ`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ksr-opz) |
| **KSL** | How much the level drops as notes go higher | [`OPZX7_OP[0-7]_KSL_OPZ`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ksl-opz) |

#### MODE = OPS

The OPS arrangement alone **has a break point**. Either side of a chosen pitch, the bend can be set separately.

| Knob | What it does | Automation |
| --- | --- | --- |
| **BREAK.PT** | The pitch used as the break point (note number) | [`OPZX7_OP[0-7]_KS_BP`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ks-bp) |
| **L.CURVE / R.CURVE** | How it bends either side of the break point | [`OPZX7_OP[0-7]_KS_LC`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ks-lc) |
| **L.DEPTH / R.DEPTH** | How far it drops either side of the break point | [`OPZX7_OP[0-7]_KS_LD`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ks-ld) |
| **RT.SCALE** | How much it reaches the speed of the envelope | [`OPZX7_OP[0-7]_KS_RS`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-ks-rs) |

### MASK / PANPOT / OPTIONAL

Silencing an operator, position in the stereo field, and extra behaviour.

| Knob | What it does | Automation |
| --- | --- | --- |
| **MASK** | Do not sound this operator | [`OPZX7_OP[0-7]_MASK`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-mask) |
| **Enable** | Use panning | [`OPZX7_PANPOT_EN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-panpot-en) |
| **PANPOT** | Position. 0 is left, 15 centre, 31 right | [`OPZX7_PANPOT`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-panpot) |
| **OP STEREO** | Use a position per operator ([PANNER](#panner)) (**ours**, from 4.5.0) | [`OPZX7_STEREO_EN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-stereo-en) |

### PANNER

Places operators to the left or right of the listener, and in front or behind, and gives them a width (**ours**,
from 4.5.0). Everything is in **metres**. The section sits below **OPTIONAL** in the operator settings. It only works while **OP STEREO** in
PANPOT is on. It is off by default, and while it is off the sound is the same as before.

| Knob | What it does | Range | Default | Automation |
| --- | --- | --- | --- | --- |
| **PAN** | Left-right position. Positive is right, negative left | -10 – 10 m | 0 | [`OPZX7_OP[0-7]_ST_PAN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-st-pan) |
| **DEPTH** | Front-back position. Positive is in front, negative behind | -10 – 10 m | 0 | [`OPZX7_OP[0-7]_ST_DEPTH`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-st-depth) |
| **USE WIDTH** | Use WIDTH | ON / OFF | OFF | [`OPZX7_OP[0-7]_ST_WIDTH_EN`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-st-width-en) |
| **WIDTH** | How wide the source itself is | 0 – 10 m | 0 | [`OPZX7_OP[0-7]_ST_WIDTH`](/2686V-v4-Manual/en/reference/automation/opzx7/#opzx7-op-0-7-st-width) |

With PAN and DEPTH at 0 and USE WIDTH off, the operator sounds from where the listener is, which is the same sound
as with OP STEREO off.

#### How the position changes the sound

The farther from the listener, the quieter and duller the sound. Both the level and the left-right balance come from
the distance PAN and DEPTH make together.

| Position | Level | Left-right |
| --- | --- | --- |
| 1 m in front or behind | about -0.6 dB | centre |
| 5 m in front or behind | about -7 dB | centre |
| 10 m in front or behind | about -12 dB | centre |
| 1 m to the right | about -0.6 dB | slightly right |
| 5 m to the right | about -7 dB | far right |
| 10 m to the right | about -12 dB | almost hard right |
| 5 m to the right, 10 m in front | about -13 dB | towards the right |

- Moving PAN alone also lowers the level with the distance. Make up for it with TL if you want to keep the level
- With the same PAN, the farther DEPTH takes it to the front or back, the closer it comes to the centre
- Front and back have the same level, but the sound is **duller behind**

#### The width of the source (WIDTH)

With **USE WIDTH** on, the operator's sound can be spread to the left and right. The same width sounds narrower the
farther away it is. The figures are a guide, with the widest possible spread as 100%.

| WIDTH | PAN and DEPTH at 0 | 10 m in front |
| --- | --- | --- |
| 2 m | about 37% | about 10% |
| 5 m | about 71% | about 24% |
| 10 m | about 89% | about 44% |

- A copy shifted by about 90 degrees is added to the left and taken from the right. When left and right are summed
  to mono the copy cancels out, so the sound does not thin
- The wider the setting, the slightly louder each side becomes (about 2.5 dB at the widest)
- With PAN far to one side the other side is quiet, so the width is harder to hear
- USE WIDTH changes the phase of the operator, so the way it blends with other carriers changes slightly. This is
  so even with WIDTH at 0 m
- On headphones, low notes may seem to lean to one side. Lower WIDTH if that bothers you

#### Where it applies

- It applies **only where a carrier is output**. Modulation and feedback stay mono, as before. Even for an operator
  that is both a carrier and a modulator, its modulation of the others does not change
- The knobs can only be moved while the TARGET operator is a carrier (WIDTH also needs USE WIDTH on). While **ALG ENV** is in use, operators that
  are not carriers in the current ALG can be moved too
- The channel's own **PANPOT** and the unison spread are applied after this
- It adds no reverberation, so combine it with the [REVERB](/2686V-v4-Manual/en/fx/reverb/) effect for more distance
- Choosing **STEREO PAN** / **STEREO DEPTH** / **STEREO WIDTH** as the TARGET of [PARAM ENV](/2686V-v4-Manual/en/chips/common/#param-env256) or
  [TAP PARAM SEQUENCER](/2686V-v4-Manual/en/chips/common/#tap-param-sequencer) moves them while the note sounds

:::tip[The position after release]
LR in PARAM ENV (the value it heads for after release) starts at 0 m. To keep the position after the key is
released, set LR to the same value.
:::

## Envelopes per operator

This channel can give every single operator its own:

- SSG software level envelope (6 taps / 11 taps)
- Pitch envelope (3 taps / 11 taps)

They run separately from the envelopes that apply to the whole chip, so you can **have each operator move differently and then move the whole thing again** on top.

## Shared sections

The following do not belong to any one chip. They are all described under
[Shared sections](/2686V-v4-Manual/en/chips/common/).

| Section | What it does |
| --- | --- |
| [**QUALITY**](/2686V-v4-Manual/en/chips/common/#quality) | Drops bit depth and sample rate for texture |
| [**ENVELOPE**](/2686V-v4-Manual/en/chips/common/#envelope) | [AMP ENV](/2686V-v4-Manual/en/chips/common/#amp-env) / [SSG HW AMP ENV](/2686V-v4-Manual/en/chips/common/#ssg-hw-amp-env) / [SSG SW AMP ENV\[256\]](/2686V-v4-Manual/en/chips/common/#ssg-sw-amp-env256) / [PITCH ENV](/2686V-v4-Manual/en/chips/common/#pitch-env) / [SSG HW PITCH ENV](/2686V-v4-Manual/en/chips/common/#ssg-hw-pitch-env) / [SSG SW PITCH ENV\[256\]](/2686V-v4-Manual/en/chips/common/#ssg-sw-pitch-env256) |
| [**WT PITCH MOD**](/2686V-v4-Manual/en/chips/common/#wt-pitch-mod) | Pitch modulation from wavetable memory |
| [**WT AMP MOD**](/2686V-v4-Manual/en/chips/common/#wt-amp-mod) | Level modulation from wavetable memory |
| [**UNISON/HARMONY**](/2686V-v4-Manual/en/chips/common/#unisonharmony) | Stacks copies of the note to thicken it |
| [**UTILITY**](/2686V-v4-Manual/en/chips/common/#utility) | Reading and writing parameters. **[IM]FM Params** loads an OPNA / OPN / OPL / OPL3 / OPM sound ([passing sounds](/2686V-v4-Manual/en/chips/common/#passing-sounds-between-the-fm-chips-and-opzx7s)) |

For the details of QUALITY, see [the reference](/2686V-v4-Manual/en/reference/lists-quality/).

## Curve editing

On 2686V and OPZX7S you can pick **how a value changes** from more than thirty curves. **In the OPZX7S plugin curve editing is standard**, and there is no way back to the old linear mode.

See the ADV tab for the details.

## MML entry

It takes the same family of symbols as OPM: `AR` `D1R` `D1L` `D2R` `RR` `TL` `MUL` `MASK` `DT1` (`DT` / `DTO`) `DT2` (`DTT`).

For how to write it, see [MML entry](/2686V-v4-Manual/en/reference/mml/).

## How heavy it is

Operators that do not reach the output are not calculated (from 4.5.0), so disconnecting the ones you do not
use makes a patch lighter. If it is still too heavy, try the settings under
[Reducing the load](/2686V-v4-Manual/en/guide/screen/#reducing-the-load) in SETTINGS.

## Automation

The full list of what OPZX7S exposes to the DAW is under
[OPZX7S automation](/2686V-v4-Manual/en/reference/automation/opzx7/), with IDs, types, ranges and
defaults.
