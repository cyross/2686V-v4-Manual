---
title: Reading the screen
description: Where things are, and how the shared controls behave
sidebar:
  order: 3
---

Every plugin is laid out the same way. This page covers the parts they share.

## The main division

In the instruments, the screen splits into **tabs on the left and the FX pane on
the right**.

| Where | What's there |
| --- | --- |
| Left (tabs) | the sound channels, plus ADV / PRESET / SETTINGS / COLORS / ABOUT |
| Right (pane) | FX. **It stays put as you switch tabs** |

FX is always visible so that you can adjust the effects no matter which chip you
happen to be working on.

:::note
**In 2686VFX, FX is a tab.** There are no sound-chip tabs, so there is nothing
for it to sit beside.
:::

## The tabs

They run left to right. Which ones you get depends on the plugin (see
[Choosing a plugin](/2686V-v4-Manual/en/plugins/compare/)).

### Sound chip tabs

OPNA / OPN / OPL / OPL3 / OPM / OPZX7S / SSG / WT / WT2 / WT+ / RHYTHM /
ADPCM / ADPCM+ / BEEP

**Only the chip on the open tab sounds.** To layer them, use separate DAW
tracks.

Tab colours vary by family, so the FM, SSG, wave-memory and PCM groups are
distinguishable at a glance.

### The other tabs

| Tab | What's there |
| --- | --- |
| **ADV** | curve editing — how a value changes over time (2686V / OPNV / OPLV / OPM / OPZX7S / PULSEV / WTV / PCMV) |
| **PRESET** | saving and loading presets, favourites, history, filtering by format and channel |
| **SETTINGS** | behaviour, folder locations, file format |
| **COLORS** | changing the interface colours |
| **ABOUT** | version and licence |

## The FM and RHYTHM tabs — envelope displays and TARGET

The OPNA / OPN / OPL / OPL3 / OPM / OPZX7S / RHYTHM tabs have **envelope displays at
the top and a single set of settings below**. Rather than repeating the
settings for every operator (or pad), there is one set, and **TARGET** chooses
which one it points at.

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_opzx7s.png" alt="OPZX7S channel" style="width:600px;" />
	<figcaption>OPZX7S: each frame shows the WAVE SHAPE wave and an envelope</figcaption>
</figure>

| Part | What it does |
| --- | --- |
| Large frame on the left | a large view of the operator (or pad) TARGET points at (from 4.0.0). On tabs with a wave (OPZX7S / RHYTHM), the wave is shown large above it. Switching TARGET updates it at once |
| Zoom | The large frame and the channel graphs can be stretched sideways (from 4.0.0): 1.0–32.0 times with the knob below (while dragging its bar, **Shift** aligns to 0.1, **Ctrl** to 1 and **Ctrl + Shift** to 10, from 4.2.0; **Alt** to 100, from 4.3.0), or directly with the x1 / x2 / x4 / x8 / x16 / x32 buttons. The mouse wheel over the graph changes it too; **drag with the right button** or use the scroll bar below to move along. The small frames do not zoom |
| Small frames on the right | one envelope display per operator (or pad), four to a row. **Clicking one moves TARGET there** |
| Outline | only the frame TARGET points at is drawn with a heavy border |
| TARGET | the operator (or pad) the settings below point at. It is remembered when the window closes |
| Name | to the right of TARGET, the name of what it points at ("オペレーター1", "Pad 1 (BD)" and so on) |
| AMP / PIT / SSG / S256 / P256 / PRM | **which envelope the envelope displays show** — switched for all frames at once, not per frame. **PRM** is PARAM ENV[256] (from 4.3.0, FM chips and RHYTHM) |
| <> / >< | **open all** / **fold all** the setting columns below (from 4.3.0). A folded column is 30 px wide |
| Setting columns | one section per column, side by side; the scrollbar underneath reaches the rest. **Click a column's name to fold it to 30 px**, and click again to unfold it (from 4.3.0). Folded columns are saved in the preset |

What a frame shows differs a little by tab.

| Tab | In each frame |
| --- | --- |
| OPNA / OPN / OPL / OPL3 / OPM | the envelope |
| OPZX7S | the WAVE SHAPE wave and the envelope |
| RHYTHM | the loaded sample's waveform and the envelope |

The frames do not each get their own switch because the envelope displays are there
**to be compared** — showing a different thing in each would leave nothing to
compare.

The columns start open. A few short sections share a column (OPN's
"KEY SCALE / MUL/DET / FIX / N88 LFO", for example).

On the FM tabs, the KEY SCALE / MUL/DET column sits right next to the
AMP ENV / OPTIONAL column (from 4.3.0), since the two are often edited together.

**Ctrl + ← / →** steps TARGET one at a time and **Ctrl + a digit** jumps to that
number ([Keyboard shortcuts](/2686V-v4-Manual/en/reference/shortcuts/)).

## Shared controls

### Category headings

Related controls sit under a heading. **The lamp at its left shows whether it is
open.** Press the heading to open or close it. The FM chips' ALGORITHM/FEEDBACK
can be folded too since 4.0.0, and starts open.

While it is open, a backdrop sits behind its contents, so you can see where the
category ends.

**The heading's colour tells you what kind of feature it is.**

| Colour | Meaning |
| --- | --- |
| Yellow | a feature the real chip had |
| Blue | something that moves level (AMP ENV, SSG SW AMP ENV[256], WT AMP MOD, …) |
| Turquoise | something that moves pitch (PITCH ENV, SSG SW PITCH ENV, WT PITCH MOD, …) |
| Purple | the LFO |
| Cyan | anything else (OPTIONAL, UNISON・HARMONY, FIX, MUL・DET) |
| Red | sound quality (QUALITY) |
| Lime | other things this plugin adds |
| Off-white | a major category (below) |

Blue, turquoise, purple and cyan are all either **things the drivers of the
day did in software** or additions of ours. There were too many of them for a
single cyan to stay readable, so 3.1.0 splits them by role.

The order follows the same grouping: **hardware-derived sections come first**,
then level, then pitch, then the LFO.

### Sections that are switched off

Many sections start with a **Bypass** or **Enable** switch. While a section is
switched off (has no effect), **the controls inside are disabled and dimmed**,
so you do not end up adjusting controls that cannot change the sound. The switch
itself always stays clickable.

LFO sections have separate PM and AM switches. Controls that belong to only one
side follow that side's switch; the shared controls (speed, shape, sync) stay
enabled while either side is on.

Switching the TARGET or loading a preset updates this to match the switches of
the new target.

### Major categories — [[AMP ENV]] / [[PITCH ENV]]

Of the sections that act on the whole channel, the ones that move level are
gathered under a **[[AMP ENV]]** heading and the ones that move pitch under
**[[PITCH ENV]]**. There are enough of them that a plain vertical list was hard
to follow. Added in 3.4.0.

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/major_category.png" alt="Major categories" style="width:212px;" />
	<figcaption>SSG with [[AMP ENV]] open and [[PITCH ENV]] closed</figcaption>
</figure>

| Major category | Sections inside |
| --- | --- |
| **[[AMP ENV]]** | AMP ENV / SSG HW AMP ENV / SSG SW AMP ENV[256] / WT AMP MOD |
| **[[PITCH ENV]]** | PITCH ENV / SSG HW PITCH ENV / SSG SW PITCH ENV[256] / WT PITCH MOD |
| **[[PARAM ENV]]** | PARAM ENV[256] (channel; from 4.3.0) |
| **[[TAP SEQUENCER]]** | TAP AMP SEQUENCER / TAP PITCH SEQUENCER / TAP PARAM SEQUENCER (from 4.3.0) |

- They appear on the OPNA / OPN / OPL / OPL3 / OPM / OPZX7S / SSG / WT / WT2 /
  WT+ / ADPCM / ADPCM+ / BEEP tabs. The order of the sections is unchanged
- Only the sections the tab actually has go inside. The FM tabs have no
  channel-wide PITCH ENV
- The heading has an off-white background. The lamp colours, and pressing it to
  open or close, work like any other heading
- **They start closed.** Opening one lays its sections out on a backdrop
- If simple view hides every section inside, the major category heading is
  hidden too
- Closing a major category **does not change the sound**

### Language

You can choose the display language between Japanese and English from the dropdown at the top of the SETTINGS tab.

The options are always shown in their respective native scripts — "日本語" for Japanese and "English" for English. This ensures that even if you accidentally switch to a language you cannot read, you can easily find your way back.

By default, the plugin automatically detects your OS language (falling back to English for any language other than Japanese). Switching the language rebuilds the screen on the fly.

### Simple view

There are enough sections that a tab runs long, so SETTINGS carries a switch
that **keeps the ones you use and folds the rest away**. It only hides what is
on screen — **the sound does not change**, and the values of the hidden
sections stay as they were.

The first time the window opens, you are asked whether to turn it on
([the initial settings question](/2686V-v4-Manual/en/guide/install/#the-initial-settings-question)).

What gets hidden is decided per tab, and **a section the channel has as a
feature of the real chip stays**. That is why SSG keeps SSG HW AMP ENV, and
WT / WT2 / WT+ keep WT PITCH MOD. In 2686VFX the modulation panels are hidden
and the effect panels stay.

Turning it on reveals **Simple view customisation** below it. Anything ticked
there is kept on screen even while simple view is on.

| Sections |
| --- |
| AMP ENV / SSG HW AMP ENV / SSG SW AMP ENV[256] / WT AMP MOD |
| PITCH ENV / SSG HW PITCH ENV / SSG SW PITCH ENV[256] / WT PITCH MOD |
| LFO / MUL・DET / FIX / UNISON・HARMONY |
| TAP SEQUENCER (TAP AMP / TAP PITCH SEQUENCER) |
| PARAM ENV[256] (channel and operators; from 4.3.0) |
| TAP PARAM SEQUENCER (from 4.3.0) |

The setting is saved to the settings file along with everything else.

Where sections are laid out side by side, as on the FM and RHYTHM tabs, **a
hidden section takes its whole column with it and the columns to its right
move left.**

#### Bypassing what is hidden

Hiding is display only, so **the sound is the same as before you hid
anything**. To switch the hidden sections off in one go, press
**[Bypass hidden sections]**, which sits to the right of the simple view
switch. Only the sections currently hidden are switched off; anything you kept
on screen through customisation is left alone. The button is disabled while
simple view is off.

**MUL・DET** and **UNISON・HARMONY** carry no on/off switch — only values — so
they are left alone. On the **LFO** both PM and AM are switched off.

#### Opening and closing sections in bulk — OP / CL

**[OP]** and **[CL]** at the top right tidy up which sections are expanded.
They cover the same sections as simple view, and **apply to every channel,
every operator and every pad at once.**

| Button | What it does |
| --- | --- |
| **OP** | expands the sections that are not switched off |
| **CL** | collapses the sections that are switched off |

Use them to get to "only what I am actually using is open" in one press. They
work whether or not simple view is on. Sections with no on/off switch are left
alone by both.

Major categories follow the sections inside them. **OP** opens one if any
section inside is not switched off, and **CL** closes one if every section
inside is switched off.

### N88-BASIC(86)-style display

Turn on "Show some FM parameters as in 98 N88-BASIC(86)" in SETTINGS to
show the FM register knobs **AR / DR / SR / RR / SL / TL** **reversed**, the way
N88-BASIC(86) numbers them (it starts off).

- It covers the register knobs of OPNA, OPN, OPL, OPL3, OPM and OPZX7 (OPZX7S
  included). On OPM and OPZX7, **D1R / D2R / D1L** stand for DR / SR / SL
- For AR (0–31), setting 0 on screen means 31 inside, 1 means 30, and 31
  means 0. TL (0–127, or 0–63 on OPL / OPL3) is reversed the same way: 0 on
  screen is 127 inside
- The bar fill and the drag direction are reversed too
- [MML input](/2686V-v4-Manual/en/reference/mml/) reads AR / DR / SR / RR / SL / TL
  (D1R / D2R / D1L) reversed in the same way
- **Only the display changes.** Inside, everything keeps working with the
  values you would see with it off, so neither the sound nor the parameter
  values (presets, automation) change. The knobs switch over as soon as you
  flip it

### Where the sound is playing on the graphs

The graphs can show where the sound is playing, moving as you play (from 4.3.0). SETTINGS switches the three
separately, and on the same row you choose the rate from **15 / 30 / 60 / 120 FPS** (all start on, at 30 FPS).
Faster rates move more smoothly but cost the screen more.

| Setting | What moves |
| --- | --- |
| Move the current TAP SEQUENCER step as you play | The current-step mark of TAP AMP / PITCH / PARAM SEQUENCER (the bar and list highlight) |
| Show where PARAM ENV[256] is playing on the graph | A yellow vertical line when the graph switch is set to **PRM** |
| Show where AMP / PITCH ENV, SSG SW ENV and EG are playing on the graph | A yellow vertical line when the graph switch is set to **AMP / PIT / S256 / P256** (channel, operator and pad; AMP on FM operators is the EG) |

- The line follows the most recent note. It moves into the release when you let go and disappears when the note ends. While the envelope is held, the part from the start of the sustain to the release point is filled in translucent yellow instead (from 4.4.0; before that the whole sustain section was filled)
- A divider is always drawn where the key is released (the start of the first release section) (from 4.4.0)
- Within a part, volume envelopes (AMP ENV, EG) place it by the current level, the others by the time elapsed
- Notes played to compute the waveform previews are not shown
- While a setting is off nothing moves; the display only updates when values change
- **It only changes the display.** The sound stays the same

### Sliders

Drag the control, or type a number in directly.

- **Hover over the button** to see the value's range (can be turned off in
  SETTINGS)
- Double-click to return to the default
- **Press the name (label) on the left and drag up or down** to change the value
  too (from 4.2.0). Up raises it, and 200 px covers the whole range. When
  **STEPS** has a step size selected, it moves by that step. Without STEPS,
  **Shift** aligns to 0.1 (real-valued sliders only), **Ctrl** to 1,
  **Ctrl + Shift** to 10 and **Alt** to 100 (from 4.3.0; sliders whose range is
  narrower than 100 are left alone)

### Nudge

Every slider has a small orange **N** button at its right end (from 4.2.0).
Clicking it overlays a row of buttons just below the slider: **MIN**, the minus
buttons, **DEF** (the default), the plus buttons and **MAX**. The amounts come
from the range and interval (±1 / ±10 for 0-127, ±0.001 / ±0.01 / ±0.1 for
0.0-1.0). While **STEPS** has a step size selected, it moves by whole steps.
Click outside the row or turn the mouse wheel to close it. The sliders in Curve
editing (ADV) have it too, and K's row also has a **1** button for its default.
Nudge buttons darken while pressed, and an N button stays dark while its row is
open.

Some sliders, such as LEVEL and FIX's FREQ, keep their N button to the right of
the row and lay the nudge buttons out as rows of their own. **That "N" button
shows and hides them** — fold them away when you don't need them and the screen
gets roomier.

LEVEL also takes stepped input through **Steps**. Its N button brings up
buttons that move the value by ±1.0 / ±0.1 / ±0.01 and ones that set it straight
to 1.0, 0.5, 0.25 and so on. The RHYTHM pad's LEVEL has the same.

### Waveform previews

Loaded audio files, wave memory and envelope movement are all drawn out, so you
are never assembling something from numbers alone.

### The real-time oscilloscopes

The sound being played is shown on three scopes, L / M / R.

Their **vertical zoom** runs from 0.1x to 16x (from 4.4.0). L / M / R always share the same
zoom, and when it is not 1x the zoom is shown in the top right of each scope. In the full view,
change it with "V zoom" under the waveform preview heading (double-click for 1x). In any view,
turning the mouse wheel over a scope also changes it. The zoom is saved in the settings file
(`scopeZoom`).

### Build process preview

A separate window that builds the waveform from the current channel's settings and lays out,
stage by stage, **how the waveform is built inside the sound source** (from 4.4.0; the earlier
generated waveform preview has moved into this window). The "**Preview build process**" button
under the oscilloscopes opens and closes it. **Ctrl** + **M** opens it and builds straight away.

It is built only when **Generate** is pressed, never while you play, and no sound is played.
Press Generate again after changing a value. "Delete" removes what was built.

Applies to: all plugins with a sound source (not 2686VFX)

#### The wave frames

Eight frames sit in each of three rows.

| Row | What it shows |
| --- | --- |
| Row 1 | For FM, each operator before modulation. For RHYTHM, each pad (each played on its own key). Otherwise the sound before processing |
| Row 2 | FM only. Each operator after modulation |
| Row 3 | (1) Raw (the operators simply added up) (2) after the processing inside the sound source (after SSG HW ENV, WT AMP MOD, AMP ENV, SSG SW ENV, BIT, interpolation and LEVEL) (3) after unison (4) after CHIP DAC (5) after FX (final) |

- (1) is FM only. Unused stages keep their frame and show "OFF"
- From (3) on, L / M / R are drawn on top of each other
- For RHYTHM, row 3 is the mix of only the pads ticked under "Pads to mix"

The vertical zoom (x1 to x8) and the view cycles (1, 2, 5 or 10 cycles) are shared by every
frame. The view starts on a cycle boundary, so the waveform does not drift sideways. Change the
vertical zoom with the box to the right of the cycle buttons, or with the mouse wheel over the frames.

#### Playback

Right under the Generate row is the playback row, where a window moves along the built waveform.

| Control | What it does |
| --- | --- |
| ▶ / ❚❚ | Pause and resume |
| Loop | When on, playback returns to the top at the end (on by default). When off, it stops at the end and ▶ plays it again from the top |
| Seek bar | Chooses the position. Click or drag to move there; the mouse wheel steps one frame at a time (and pauses). The middle shows "current frame / frames". **Right-click** to type a frame number (Enter pauses on that frame, Esc cancels) |
| FPS | Frames per second (15, 30, 60 or 120; 30 by default). One frame is 1/FPS seconds, so the number of frames is length × FPS |

#### The note pattern

Decide how the keys are pressed before building.

| Control | What it does |
| --- | --- |
| Key | The key to press (C3 at first). It also decides the width of one cycle. Hidden for RHYTHM |
| Tempo | A number, or a value from the list of common ones (120 at first). "Follow DAW" uses the DAW's tempo and time signature at the moment Generate is pressed (not available in the standalone app) |
| Beat | The note of one beat (quarter or eighth) and how many per bar (1 to 12). Changing the note resets the count to its default (4 for quarter, 6 for eighth). With Follow DAW on, the DAW's time signature is used |
| Bars | How many bars to build (1 to 16; 1 at first) |
| Interval | How often a key is pressed. Whole to 32nd notes, with triplet and dotted (a quarter note at first) |
| Note | How long a key is held. Chosen the same way as Interval (a quarter note at first) |
| Include last release | When on, the build runs on through the release after the last key-up (on by default). When off, it is cut at exactly the length of the bars, so looped playback has no gap at the seam |

- Up to 30 seconds. Anything longer is cut off, and the window says so
- When the last release is included, it keeps going until the sound has been silent for 0.5 seconds

#### Switching processing off

Under "Process", groups such as envelopes and LFOs (AMP ENV, OP EG, PITCH ENV, LFO, SSG HW ENV,
SSG SW ENV, WT MOD, STEP ENV, PARAM ENV) can be switched off for the build. Only the groups the
current channel has are listed.

- They are off only when building in this window. The patch does not change, and nothing is saved
- With an envelope off, the sound stays at full level while held and stops on release. With OP EG
  off, TL no longer applies either, just as when BYPASS is pressed

#### Window size

The window can be resized. The wave frames grow and shrink with it, and both the window and the
frames can be shrunk down to **half their initial width and height**.

- When the control rows do not fit in the window, a horizontal scroll bar appears below them and
  only the control rows scroll sideways. A horizontal wheel or **Shift** + wheel over them also scrolls
- When the window is smaller than the frames' minimum, scroll bars appear at the window's edges

#### How the settings are kept

The note pattern, key, view cycles, FPS, loop and Include last release are saved in the settings
file, not in the patch. The window's colours can be changed with the COLORS items starting with
`GenWave.`, and the window follows at once.

## The file picker

Reading or writing a preset, a parameter file, a waveform or an audio sample
all open the same list, covering most of the window.

| Control | What it does |
| --- | --- |
| Keyword | While something is typed, the search reaches into the folders below. It sits with Kind and File format inside the white **Search** frame |
| Kind | Narrows to OPNA / OPM / wave (WT) and so on |
| File format | Narrows to JSON / YAML / plain |
| Heading | Each click cycles unsorted, ascending, descending |
| Folder… | Jump straight to a distant folder |
| New folder / Delete folder | Create or remove a folder here |
| Default folder | Go back to the folder set in SETTINGS |
| Pause all / Play all | Pause or resume every row preview at once (left of the cycle switch) |
| Generate / Regenerate | Build the waveform preview for that row |
| Generate all / Delete all | Do the whole folder at once |

When saving, the name field and the save button sit on a grey plate. The
current folder is shown on the blue strip above the list.

Each row's waveform preview has the same pause, seek bar and zoom as the
generated waveform. For the still pictures of wave and audio files, only the
zoom applies.

Rows are chosen with a **double click** — folders included: one click selects,
two enters. The first row goes up to the parent folder.

Parameters, presets and wave files **cannot go above the plugin's own
folder**, since there is nothing selectable outside it. Audio samples (wav)
are not restricted.

Clicking outside closes the list without choosing.

## Top right of the screen

| Button | What it does |
| --- | --- |
| Undo / redo | walks the edit history |
| Initialise | resets the open tab's parameters to their defaults |
| Panic | stops any note that got stuck on |
| Preview | shows and hides the waveform preview strip |
| OP / CL | opens and closes sections in bulk (see below) |
| View mode | cycles the three views |

## View modes

| Mode | When to use it |
| --- | --- |
| **Full** | normal editing |
| **Mini player** | checking the sound while keeping the window small |
| **Minimum** | the smallest view, for when tracks are stacked up |

## Level meters

The level of the output (after the FX) is shown between the wallpaper and the on-screen controls
(from 4.4.0): a spectrum (level per frequency band) on the left and the L / R levels at the right edge.

- In the full view they fill the bottom 3/4 of the tab content area (not the FX column). The mini
  player and the minimum view show them inside their own frames at the same proportion
- **It only changes the display.** The sound stays the same

They are set on the "level meter" row in SETTINGS and saved in the settings file.

| Setting | Choices |
| --- | --- |
| Show | On or off |
| Rate | 15 to 120 FPS (15 by default) |
| Style | LED, bar, line, 80s-90s 01 to 04 |
| Bands | 16 / 32 |
| Peak hold | On or off |

The four 80s-90s styles recall the displays of audio gear from that era.

| Style | Look |
| --- | --- |
| 80s-90s 01 | Rows of round blue LEDs; lit ones glow |
| 80s-90s 02 | Striped columns, pink at the base and light blue at the top, narrowing into the distance over a floor grid |
| 80s-90s 03 | Wide, thin segments like a vacuum fluorescent display, with dotted scales between the columns |
| 80s-90s 04 | Columns packed with fine white dots, with scale dots and a red mark at both ends |

Each style has its own colours, which can be changed in COLORS (`LevelMeter.Led.Low`,
`LevelMeter.Retro01.Dot` and so on). The L / R columns can be coloured separately from the spectrum
(`LevelMeter.Lr.Led.Low` and so on; by default they match the spectrum).

## Wallpaper

You can set an image file in the "Wallpaper" section of the SETTINGS tab to change the plugin background.

You can also change the display mode of the image using the "Wallpaper display scale" combo box.

For example, I will use the following image created with Adobe Firefly.

*From v3.4.0, this image can also be used as wallpaper.*

<p align="center">
  <img alt="Wallpaper source image" src="/2686V-v4-Manual/figures/wp/wp_sample0.png">
</p>

## Wallpaper display modes

### Stretch

<p align="center">
  <img alt="Stretch setting" src="/2686V-v4-Manual/figures/wp/wp_sample1.png">
</p>

- Stretches or shrinks the image both vertically and horizontally to fit the screen.

### Fill

<p align="center">
  <img alt="Fill setting" src="/2686V-v4-Manual/figures/wp/wp_sample2.png">
</p>

- Scales the image while maintaining its aspect ratio.
  Depending on the aspect ratio of the image, the background may be covered.

### Fit

<p align="center">
  <img alt="Fit setting" src="/2686V-v4-Manual/figures/wp/wp_sample3.png">
</p>

- "Fit": Similar to "Fill", but the background might be clipped conversely.
  Where it is clipped, a blurred version of the background is displayed behind it.

### Original

<p align="center">
  <img alt="Original setting" src="/2686V-v4-Manual/figures/wp/wp_sample4.png">
</p>

- Displays the image in its original resolution, pasted in the center.

## The keyboard

A MIDI keyboard can be shown along the bottom, so you can try a sound without
sending MIDI from the DAW. Show or hide it in SETTINGS.

For what the computer keyboard does, see
[Keyboard shortcuts](/2686V-v4-Manual/en/reference/shortcuts/).
