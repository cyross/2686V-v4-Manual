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
ADPCM / ADPCM+ / BEEP (OP24 on OP24V)

**Only the chip on the open tab sounds.** To layer them, use separate DAW
tracks.

Tab colours vary by family, so the FM, SSG, wave-memory and PCM groups are
distinguishable at a glance.

### The other tabs

| Tab | What's there |
| --- | --- |
| **ADV** | curve editing — how a value changes over time (2686V / OPNV / OPLV / OPMV / OPZX7S / OP24V / PULSEV / WTV / PCMV) |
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
| Zoom | The large frame and the channel graphs can be stretched sideways (from 4.0.0): 0.1–32.0 times with the knob below (x1 sits in the middle; below x1 from 4.4.1; while dragging its bar, **Shift** aligns to 0.1, **Ctrl** to 1 and **Ctrl + Shift** to 10, from 4.2.0; **Alt** to 100, from 4.3.0), or directly with the drop-down list on the right (x0.1 to x32, see [View zoom choices](#view-zoom-choices); from 4.4.1, x1 to x32 buttons before). Below x1 the graph is drawn squeezed towards the left of the frame. The mouse wheel over the graph changes it too; **drag with the right button** or use the scroll bar below to move along. The small frames do not zoom |
| Small frames on the right | one envelope display per operator (or pad), four to a row. **Clicking one moves TARGET there** |
| Outline | only the frame TARGET points at is drawn with a heavy border |
| TARGET | the operator (or pad) the settings below point at. It is remembered when the window closes |
| Label | the field to the right of TARGET [names](#labels--names-to-tell-things-apart) what it points at (from 4.5.0). The frames show it as "1: BD" |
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

**The heading's colour tells you what kind of feature it is.** From 4.5.0 they are all soft pastels
(the hues are unchanged).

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

### ON/OFF switches

Anything you turn on or off is an **ON/OFF switch** with a knob (from 4.5.0; it was a check box before).
Click it to flip it.

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/parts/on_off.png" alt="A row of ON/OFF switches" />
	<figcaption>OFF above, ON below</figcaption>
</figure>

| Knob | State |
| --- | --- |
| **Left** | ON |
| **Right** | OFF |

The colours are `ToggleButton.Track`, `ToggleButton.Knob` and `ToggleButton.Edge` (the rim) in COLORS.
Applies to: all plugins

Buttons that **pick one of several**, such as the graph buttons (AMP, PIT and so on) and ROUTING /
FEEDBACK in the algorithm matrix, are square. The one picked lights up as a whole, in the
colour of `ToggleButton.Knob`; the others use `ToggleButton.Track`.

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/parts/lamp_buttons.png" alt="A row of square buttons" />
	<figcaption>AMP is picked</figcaption>
</figure>

### Combo boxes, menus and buttons

Combo boxes (drop-down lists), popup menus and standard buttons have the same shape and colours on every
screen (from 4.5.0).

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/parts/popup_menu.png" alt="A popup menu" />
	<figcaption>A popup menu. The bright row is under the mouse; dimmed items cannot be picked</figcaption>
</figure>

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/parts/text_buttons.png" alt="Joined standard buttons" />
	<figcaption>Standard buttons side by side are joined and divided by a black line</figcaption>
</figure>

Buttons with a coloured background are not joined; they stand one by one.

You can change the colours with these items in COLORS.

| Control | Items |
| --- | --- |
| Combo box | items starting with `ComboBox.` (`Bg`: background, `Border`: outline, `Arrow`: triangle; those with `Popup` are for the open list) |
| Popup menu | items starting with `PopupMenu.` (`SelectedBg`: selected row, `TextDisabled`: text of items you cannot pick, `Separator`: dividing line, and so on) |
| Standard button | items starting with `TextButton.` (`BgDown`: background while pressed, `Border`: outline, `Separator`: divider between buttons, and so on) |

Applies to: all plugins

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

### SHOW / HIDE — showing parts of a section

In long sections, the blocks inside are shown and hidden with "**SHOW xxx**" and "**HIDE xxx**"
buttons (from 4.5.0). While a block is hidden the button is a bright "SHOW"; while it is shown,
a pale, slightly purple blue "HIDE". **All of them start hidden.** What is shown is not saved, and the sound does
not change.

| Section | Blocks |
| --- | --- |
| AMP ENV (OPZX7 and OP24 operators too) | AL |
| SSG HW AMP ENV, SSG HW PITCH ENV | HOLD, KEEP, PATTERNS |
| SSG SW AMP ENV[256], SSG SW PITCH ENV[256], PARAM ENV[256] | SWITCHES, LOOP, RATE, LEVEL, RR, ENDL, PATTERNS (PARAM ENV[256] has no PATTERNS) |
| WT AMP MOD, WT PITCH MOD | SLOT, HOLD, KEEP |
| TAP AMP / PITCH / PARAM SEQUENCER | LOOP, PATTERNS (TAP PARAM SEQUENCER has only LOOP) |
| LFO (OPZX7, OP24) | PM, AM, with HOLD and KEEP inside each |
| UNISON/HARMONY | ARPEGGIO, PARA-PARAM, PATTERNS |
| UTILITY | OP IM/EX (PAD IM/EX on RHYTHM), CH IM/EX |

### Clicking a list to pick the TARGET

Click a list of waves, rates, levels and so on, and **what you clicked becomes the TARGET** (from
4.5.0).

| List | What changes |
| --- | --- |
| WAVE MEMORY on WT+, the slots on ADPCM+, the waves of WT AMP MOD and WT PITCH MOD | TARGET (what loading and clearing act on; the SLOT being played does not change) |
| The rates / levels of a step envelope | R.TARGET / L.TARGET |
| The sets of TAP PARAM SEQUENCER | S.TARGET |

### Labels — names to tell things apart

Operators, pads and wave slots can each be given a name of your own, a label (from 4.5.0).
**Labels are only there to tell things apart, and do not change the sound.** They cannot be automated.

| What can have one | Where to type it | Name at first |
| --- | --- | --- |
| Operators on the FM chips | To the right of TARGET | (none) |
| RHYTHM pads | To the right of TARGET | BD, SD, RIM, TOM, CYMBAL, HI-HAT, PERC1, PERC2 |
| WT+ and ADPCM+ slots | Below SLOT and TARGET | (none) |
| The waves of WT AMP MOD and WT PITCH MOD | Below SLOT and TARGET | (none) |
| Channels | Below the preset name ([Channel labels](#channel-labels)) | (none) |
| Wave memory, effects, the FX order, sections | At the top of each ([Labels that remember a file](#labels-that-remember-a-file)) | (none) |

Where there is a TARGET, the field changes the label of **whatever TARGET points at**.

- **Enter**, or a **click outside the field**, confirms it. **Esc** brings the old label back
- Leaving the field in any other way, such as switching to another window, brings the old label back too
- A label can be up to 64 characters long, or empty
- Label changes are not covered by Undo

Graph frames and lists of waves show the label as "**number: label**" ("1: BD", for example). With no
label, operators and pads show "1:" and waves show just the number. A label that does not fit is
shortened; hover over it to see all of it.

Hover over an operator in the algorithm diagram to see its "number: label". The cells of
[the algorithm matrix](/2686V-v4-Manual/en/chips/opzx7/#the-algorithm-matrix) show the labels at both ends of the connection.

#### Channel labels

The yellow field below the preset name gives the channel itself a name. It is separate from the
preset name, and is there to say what the channel is set up as.

Loading a channel parameter file switches to the label in the file. Older files have no label, so
the file name (the part before `.param`) is used instead.

- If the current label is empty, the new one simply goes in
- If the current label is different, you are asked "Change A to B?". The file is loaded even if you
  choose "No"

The label is also shown in the "Channel label" column of [the file picker](#the-file-picker). The color behind the
field is `ChannelLabel.Bg` in COLORS.

#### Labels that remember a file

Wave memory, effects, the FX order and sections can have a label too. It keeps on screen what you
loaded, or what a setting was made for.

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/parts/file_labels.png" alt="The effects label and FX order label in 2686VFX" />
	<figcaption>The Main group in 2686VFX, with the labels for effects and the FX order</figcaption>
</figure>

| What can have one | Where the field is |
| --- | --- |
| Wave memory (WT and WT2) | At the top of the wave memory group |
| Effects | At the top of the Effects group (the Main group in 2686VFX) |
| The FX order | At the top of the Main section (in the Main group of 2686VFX, below the effects field) |
| Sections | At the top of every section that can be loaded and saved from its heading's right-click menu. It shows while the section is open |

- Sections of FM operators and RHYTHM pads keep a separate label **for each operator or pad**
- Loading or saving a file also remembers the file's name. Hover over the field to see
  "**label(file name)**"
- Loading a file switches to the label in the file. If it has none, the file name (without its kind and
  extension) is used. If the current label is empty, the new one simply goes in; if it is different, you
  are asked whether to change it. The file is loaded even if you choose "No"
- Loading a preset or a channel file takes the labels in it without asking. If it has none, they
  become empty

The colours behind the fields are `WaveMemoryLabel.Bg`, `EffectLabel.Bg`, `FxOrderLabel.Bg` and
`CategoryLabel.Bg` in COLORS. All but the wave memory label are in 2686VFX as well.

#### When a file is loaded

Loading audio or a wave into a pad or a wave slot **makes the file name (without its extension) the
label.** Clearing what was loaded brings back the name it had at first.

#### When the label is already in use

If another number in the same set already has the label, you are asked "Change A to B?". Choosing
"No" keeps the old label. If the question came up because you loaded a file, the file is loaded
either way.

You are not asked when many are read at once, as with a preset or a channel file (channel labels
aside).

#### Saving and copying

- Labels are saved in presets and DAW projects, and in the parameter files of channels, operators,
  pads, sections, effects and the FX order
- Loading an older preset that has no labels names pads and waves after their files, and leaves
  channel labels empty
- When you copy with [EDIT](/2686V-v4-Manual/en/chips/common/#edit) and the like, the labels of pads
  and waves go along with the audio or wave. Operator labels are not copied

Applies to: all plugins with a sound source. 2686VFX has only the labels for effects, the FX order and sections

### Hiding groups and opening sections together

**Right-click** a heading, or a place with nothing in it, for a list that tidies things up in one
go (from 4.5.0).

| Where you right-click | What appears |
| --- | --- |
| A group's heading | "**Hide group**", and a checklist of that group's sections |
| A place in a group with no section | A checklist of that group's sections |
| A place in the row of groups with no group | A checklist of the groups |

- In the section checklist, ticking opens a section and unticking folds it. "Open all sections"
  and "Close all sections" are there too
- In the group checklist, ticking shows a group and unticking hides it. "Show all groups" and
  "Hide all groups" are there too
- Clicking an entry does not close the checklist. **Esc**, or a click outside, closes it
- Which groups are hidden is saved per tab in the settings file. Hiding one **does not change the sound**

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

### The `*` on the preset name — unsaved changes

Changing a parameter puts a `*` in front of the preset name (from 4.5.0), to show that there are changes
you have not saved. It appears on the preset name in the channel tabs and in the
[mini player and minimum views](#view-modes). 2686VFX shows it in the mini player and minimum views only.

It goes away when:

- you save the preset
- you export a channel parameter file (in 2686VFX, the FX parameter file)
- the undo history becomes empty: everything is undone, a preset is loaded, or the history is cleared
  in SETTINGS

Exporting just an operator or a section leaves it on.

A preset that has not been saved and has no name yet is shown as "[Untitled]".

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

Turn on "Show some FM parameters as in N88-BASIC(86)" in SETTINGS to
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

### 3D waveform view

A separate window that shows the sound being played, or the waves in memory, in depth (from
4.5.0). "**Open 3D waveform view**" under the oscilloscopes opens and closes it, as does
[3DV](#the-3dv-and-stages-buttons) at the bottom left.

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/wave3d_waterfall.png" alt="The 3D waveform view's waterfall" style="width:600px;" />
	<figcaption>Waterfall. The sound right now is at the front</figcaption>
</figure>

"**View**" chooses one of three pictures.

| View | Across | Up | Into the distance |
| --- | --- | --- | --- |
| **Wavetable** | one cycle | amplitude | slots (1 at the front) |
| **Waterfall** | frequency (20 Hz to 20 kHz) | level (-90 to 0 dB) | time (now at the front; about 1.6 seconds) |
| **3D scope** | one cycle | amplitude | time (now at the front) |

- **Wavetable** is a map of how the tone moves as the slot changes. The slot being played is drawn
  in a different colour. "**Use**" chooses between WT+ (32 slots), the PITCH MOD and AMP MOD of
  WT / WT2 (8 slots) and ADPCM+ (32 slots). What the plugin does not have cannot be chosen
- **Waterfall** and **3D scope** show the sound after the FX. The 3D scope finds the pitch, cuts
  out one cycle, and shows the pitch at the top right

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/wave3d_scope.png" alt="The 3D waveform view's 3D scope" style="width:600px;" />
	<figcaption>3D scope</figcaption>
</figure>

| Control | What it does |
| --- | --- |
| Pause | Stops the picture so you can look at it |
| Peak values | Writes values at the peaks and dips of the front line (on Wavetable, of the slot being played). Up to eight; on by default |
| V zoom | x0.1 to x16. Change it with the knob, the buttons to its right, or the wheel over the picture. Double-click for x1 |

It can be operated with keys too ([keyboard shortcuts](/2686V-v4-Manual/en/reference/shortcuts/#3d-waveform-view)).
The window's wallpaper is set under "3D waveform preview" in SETTINGS, and its colours with the
COLORS items starting with `Wave3D.`.

Applies to: all plugins with a sound source (not 2686VFX)

### The 3DV and Stages buttons

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/parts/preview_buttons.png" alt="The MIDI lamp and the 3DV, Stages and Close buttons" />
	<figcaption>"3DV", "Stages" and "Close", right of the MIDI lamp</figcaption>
</figure>

They sit to the right of the MIDI lamp at the bottom left (from 4.5.0). They are there in the
smaller views too. They appear only while a sound chip tab is open.

| Button | What it does |
| --- | --- |
| **3DV** | Opens and closes the 3D waveform view |
| **Stages** | Opens a build process preview window. Every press opens another |
| **Close** | Closes every open build process preview window |

### Build process preview

A separate window that builds the waveform from the current channel's settings and lays out,
stage by stage, **how the waveform is built inside the sound source** (from 4.4.0; the earlier
generated waveform preview has moved into this window). The "**Preview build process**" button
under the oscilloscopes opens it. **Ctrl** + **M** opens it and builds straight away.

It is built only when **Generate** is pressed (or automatically, see below), never while you
play, and no sound is played. "Delete" removes what was built. While it builds, the window is
covered by a loading screen (bouncing bars and "Building the waveform…", from 4.4.1).

The window is not kept on top (from 4.4.1; it always was before). To keep it on top, turn on
"**Keep the build process preview on top**" in SETTINGS (off by default; applies
straight away to an open window).

#### Opening several windows

Every press of "Preview build process" or "Stages" opens another window (from 4.5.0). Each window has
**its own** [Draw](#draw--how-the-frames-are-drawn) setting, so you can compare amplitude and frequency side by side.

- From the second window on, it shows the same waveform as the one already open, slightly offset
- Each title ends with a number in the order the windows were opened, such as "**Build process preview [1]**".
  Closing one window does not change the other numbers, and the count goes back to [1] once all are closed
- Draw, the playback position and the view zoom belong to each window. Tempo, key, view cycles, Process
  and the rest stay the same in every window, whichever one you change them in
- Close windows one at a time with their close button, or all at once with "**Close all previews**" or
  "**Close**" at the bottom left

#### Building automatically

From 4.4.1, "Generate" can be pressed for you. It does not redraw while notes play (it is not
real-time).

- While the window is open, it builds once you stop editing parameters and the **wait time** has
  passed. Nothing is built while the window is closed
- When the window opens, it builds straight away if anything has been edited. The first time it
  is opened after start-up (after the DAW is launched), it builds even if every parameter is
  still at its initial value
- Edits are taken from parameters (including DAW automation), changes that go on the undo history
  (such as step tables), and this window's note pattern, processing and mixed pads. Nothing is
  built while a control is held with the mouse

The "**Auto-generate**" row under "Build process preview" in SETTINGS turns it on or off (on by
default) and sets the wait time (0.1 to 5.0 seconds, 1.0 by default). With it off, press
Generate again after changing a value.

Applies to: all plugins with a sound source (not 2686VFX)

#### The wave frames

Eight frames sit in each of three rows.

| Row | What it shows |
| --- | --- |
| Row 1 | For FM, each operator before modulation. For RHYTHM, each pad (each played on its own key). Otherwise the sound before processing |
| Row 2 | FM only. Each operator after modulation |
| Row 3 | (1) Raw (the operators simply added up) (2) after the processing inside the sound source (after SSG HW ENV, WT AMP MOD, AMP ENV, SSG SW ENV, BIT, interpolation and LEVEL) (3) after unison (4) after CHIP DAC (5) after FX (final) |

- (1) is FM only. Unused stages keep their frame and show "OFF"
- From (3) on, L / M / R are drawn on top of each other. So are (1) and (2) while
  [OP STEREO](/2686V-v4-Manual/en/chips/opzx7/#panner) is on (from 4.5.0). The operators in rows 1 and 2 are shown before they
  are placed
- For RHYTHM, row 3 is the mix of only the pads ticked under "Pads to mix"
- On OPZX7S, operators that do not reach the output through the algorithm are not built, and their
  frames say "Not used by the algorithm" (from 4.5.0)
- OP24 has 24 operators. From OP9 on, scroll sideways with the scroll bar to the right of row 1's
  heading, or **Shift** + wheel over the frames

The vertical zoom (**view zoom**) and the view cycles (1, 2, 5 or 10 cycles) are shared by every
frame. The view starts on a cycle boundary, so the waveform does not drift sideways. Change the
view zoom with the "View zoom" box to the right of the cycle buttons, or with the mouse wheel over
the frames (one choice at a time).

##### Draw — how the frames are drawn

"**Draw**", to the right of FPS, chooses how the frames are drawn (from 4.5.0). It applies to
every frame in that window. It starts at 2D (amplitude), and after that at whatever you chose last.

| Draw | Across | Up | Good for |
| --- | --- | --- | --- |
| **2D (amplitude)** | time | amplitude | The shape of the wave (as before) |
| **2D (frequency)** | frequency | level | The spread of overtones right now |
| **Waterfall** | frequency | level | How the overtones change (earlier is further back) |
| **3D scope (amplitude)** | time | amplitude | How the wave changes (earlier is further back) |
| **3D scope (frequency)** | frequency | level | How the strength of each multiple of the fundamental changes (earlier is further back) |

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/stage_waterfall.png" alt="The build process preview drawn as a waterfall" style="width:600px;" />
	<figcaption>Waterfall</figcaption>
</figure>

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/stage_scope_freq.png" alt="The build process preview drawn as a 3D scope (frequency)" style="width:600px;" />
	<figcaption>3D scope (frequency)</figcaption>
</figure>

- The three with depth put the playback position at the front and about 0.8 seconds behind it
- 2D (frequency) and 3D scope (frequency) run across from 0 Hz to a multiple of the fundamental.
  View cycles of 1, 2, 5 and 10 give 8, 16, 32 and 64 times (up to 8 kHz)
- The view zoom only affects the two amplitude drawings
- **Point at a line to see the value there**: frequency, level and the multiple of the fundamental
  on the frequency drawings, and amplitude on the amplitude ones

##### View zoom choices

The build process preview's and the file picker's view zoom, and the envelope graphs'
horizontal zoom, all choose from the same list (from 4.4.1; x1 to x8 before). Each starts at x1.

| Range | Choices |
| --- | --- |
| Below x1 | x0.1, x0.125, x0.167, x0.2, x0.25, x0.3, x0.333, x0.4, x0.5, x0.6, x0.625, x0.667, x0.7, x0.75, x0.8, x0.833, x0.875, x0.9 |
| x1 and above | x1 to x8 (in steps of 1), x12, x16, x24, x32 |

#### Playback

Below the "Processing" row (below the scroll bar when one is shown) is the playback row, where a
window moves along the built waveform (from 4.4.1; it was right under the Generate row before).
Horizontal dividers run below the first row ("Generate" and so on) and below the "Processing" row.

| Control | What it does |
| --- | --- |
| ▶ / ❚❚ | Pause and resume |
| Loop | When on, playback returns to the top at the end (on by default). When off, it stops at the end and ▶ plays it again from the top |
| Seek bar | Chooses the position. Click or drag to move there; the mouse wheel steps one frame at a time (and pauses). The middle shows "current frame / frames". **Right-click** to type a frame number (Enter pauses on that frame, Esc cancels) |
| FPS | Frames per second (15, 30, 60, 120 or 240; 30 by default; 240 is from 4.5.0). One frame is 1/FPS seconds, so the number of frames is length × FPS |

Playback starts as soon as the build is done. To have it wait at the top instead, turn off "**Play
as soon as it is built**" in SETTINGS (from 4.5.0).

Playback, stepping and the view zoom can be operated with keys too
([keyboard shortcuts](/2686V-v4-Manual/en/reference/shortcuts/#build-process-preview), from 4.5.0).

#### The note pattern

Decide how the keys are pressed before building.

| Control | What it does |
| --- | --- |
| Key | The key to press (C3 at first). It also decides the width of one cycle. Hidden for RHYTHM |
| Tempo | A number, or a value from the list of common ones (120 at first). "Follow DAW" uses the DAW's tempo and time signature at the moment Generate is pressed (not available in the standalone app) |
| Beat | The note of one beat (quarter or eighth) and how many per bar (1 to 12). Changing the note resets the count to its default (4 for quarter, 6 for eighth). With Follow DAW on, the DAW's time signature is used |
| Bars | How many bars to build (1 to 16; 1 at first) |
| Key-on interval | How often a key is pressed. 8, 4 and 2 whole notes, then whole to 32nd notes, with triplet and dotted (a quarter note at first). Called "Interval" in 4.4.0; the whole-note multiples are from 4.4.1 |
| Note | How long a key is held. Chosen the same way as Key-on interval (a quarter note at first). Keys are released after 30 seconds at most |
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
- While the headroom in SETTINGS is in use, **HEADROOM** is listed too (from 4.5.0). Switch it off
  to build without the headroom gain

#### Window size

The window can be resized. The wave frames grow and shrink with it, and both the window and the
frames can be shrunk down to **half their initial width and height**.

- When the control rows do not fit in the window, a horizontal scroll bar appears below them and
  only the control rows scroll sideways. A horizontal wheel or **Shift** + wheel over them also scrolls
- When the window is smaller than the frames' minimum, scroll bars appear at the window's edges

#### How the settings are kept

The note pattern, key, view cycles, Draw, FPS, loop and Include last release, and everything under
"Build process preview" in SETTINGS, are saved in the settings file, not in the patch. The window's
wallpaper can be chosen in SETTINGS (from 4.5.0). The window's colours can be changed with the COLORS items starting with
`GenWave.`, and the window follows at once.

## The file picker

Reading or writing a preset, a parameter file, a waveform or an audio sample
all open the same list, covering most of the window.

| Control | What it does |
| --- | --- |
| Keyword | While something is typed, the search reaches into the folders below. It sits with Kind and File format inside the white **Search** frame. When a search takes a while, "Searching" covers the list; you can keep typing in the meantime (from 4.5.0) |
| Kind | Narrows to OPNA / OPM / wave (WT) and so on |
| File format | Narrows to JSON / YAML / plain |
| Heading | Each click cycles unsorted, ascending, descending |
| Channel label | The column showing the [label](#channel-labels) in each channel parameter file (from 4.5.0) |
| Folder… | Jump straight to a distant folder |
| New folder / Delete folder | Create or remove a folder here |
| Default folder | Go back to the folder set in SETTINGS |
| ■ / ▶ | Pause or resume every row preview at once ("Pause all" / "Play all", shown in the tooltip) |
| << | Rewind every preview to the start. Paused ones stay paused, showing the first frame (from 4.4.1) |
| Generate / Regenerate | Build the waveform preview for that row |
| Generate all / Delete all | Do the whole folder at once |

When saving, the name field and the save button sit on a grey plate. The
current folder is shown on the blue strip above the list.

Each row's waveform preview has the same pause, seek bar and view zoom as the
build process preview. For the still pictures of wave and audio files, only the
view zoom applies. Built previews are kept in files, so they are not built again
the next time; "Clear all previews" in SETTINGS removes them all.

### How row previews are built and shown

The row below "Folder…" (below "Name" when saving) chooses how the row previews are
built and shown (from 4.4.1). It is shared by every folder and saved to the settings file.

| Group | Control | What it does |
| --- | --- | --- |
| Build | Tempo | BPM. DAW sync is available (not in the standalone app) |
| Build | Bars | How many bars to build (1 to 16) |
| Build | Key-on interval | How often a key is pressed. 8, 4 and 2 whole notes, then whole to 32nd notes, with triplet and dotted (a quarter note, with triplet and dotted off, at first) |
| Build | Note length | How long a key is held. Chosen the same way as Key-on interval |
| Build | Key | The key to press (C3 at first) |
| Show | Cycles | How many cycles each box shows (1, 2, 5 or 10) |
| Show | View zoom | Vertical zoom (x0.1 to x32, see [View zoom choices](#view-zoom-choices)). Applies to every row; each row's own box still works |
| Show | FPS | Frames per second (15, 30, 60, 120 or 240; 30 at first; 240 is from 4.5.0) |
| Show | Row height | "Narrow-", "Narrow", "Medium", "Wide" or "Wide+" (49, 67, 85, 121 or 175 px; "Medium" at first), or the number on the right (49 to 400 px). Only the height of the waveform changes (from 4.5.0) |
| Show | Draw | [How the waveform is drawn](#draw--how-the-frames-are-drawn). It applies to parameter file rows; the pictures of wave and audio files stay 2D (from 4.5.0) |

- The time signature is 4/4 (the DAW's with DAW sync). Keys are released after 30 seconds at
  most, and a preview is never longer than 60 seconds. By default it is 120 BPM, one bar of four
  quarter notes
- Every file is built the same way, so files can be compared. Up to 4.4.0 it was always the
  fixed "one A2 note for 10 seconds"
- **Only the previews built the current way are kept, one per file** (from 4.5.0). Change the way
  they are built and build again, and the earlier ones are gone; going back means building them
  again too
- With "**Auto-generate all previews**" on in SETTINGS, opening a folder with any preview missing builds all of them (from 4.4.1; off by default)

When saving, the name field holds **only the name**. The extension is shown to the right of the
field and is added when the file is written (from 4.5.0). **Clicking** a file in the list puts its name
in the field (from 4.5.0), so you can save under the next number without typing it all again.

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

They are set on the "**Show level meters**" row under "Display" in SETTINGS and saved in the settings file.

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

## SETTINGS

The settings for how the plugin behaves are gathered on the SETTINGS tab. From 4.5.0 they are
grouped into **major categories** and scroll vertically. All of them start folded; click a heading
to open one.

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/settings.png" alt="The SETTINGS tab" style="width:690px;" />
	<figcaption>The SETTINGS tab</figcaption>
</figure>

The first row has "Output file format", "**<>**" to open every category and "**><**" to fold them
all.

| Category | What's in it |
| --- | --- |
| **Wallpaper (main)** | The [wallpaper](#wallpaper) file and how it fits |
| **Folders** | The folder each kind of file starts in ([formats and locations](/2686V-v4-Manual/en/files/format/)) |
| **Display** | [Simple view](#simple-view), tooltips, the virtual MIDI keyboard, [level meters](#level-meters) and toggle alignment (left by default) |
| **Headroom** | The gain that leaves room in the output |
| **FM parameters** | Applying MUL/DET and FIX in real time, [rendering voices on several CPU threads](#render-voices-on-several-cpu-threads), [the N88-BASIC(86) display](#n88-basic86-style-display) and [hardware rates and DT](#hardware-rates-and-dt) |
| **Load reduction** | [Load reduction mode](#load-reduction-mode-and-features-onoff), Features on/off and [Use GPU](#use-gpu) (only plugins with OPZX7 or OP24) |
| **Frame rates** | [Where the sound is playing on the graphs](#where-the-sound-is-playing-on-the-graphs) |
| **File browser** | Auto-generate all previews |
| **Build process preview** | Auto-generate, wait, keep on top, play as soon as it is built, and the window's wallpaper |
| **3D waveform preview** | The 3D waveform view's wallpaper |

2686VFX has three of them: Wallpaper (main), Display and Frame rates.

### Hardware rates and DT

Turn on "**Match FM rates and DT to the hardware**" and the following three take the hardware's
values (from 4.5.0; off by default). It applies from the next key you press.

| What | With it on |
| --- | --- |
| RR 0 and 1 | Their length follows the same formula as the other values: 14.75 and 7.373 seconds on chips whose RR runs 0–15, 14.75 and 10.43 seconds on those whose RR runs 0–31 |
| The fastest rates (effective rate 60 and up) | Shorter still, rather than being cut off at 0.001 seconds |
| DT on OPNA and OPN, and DT1 on OPM | 1–3 raise the pitch and 5–7 lower it (the other way round with it off). The amount also becomes one in Hz that depends on the pitch |

- On OPL, OPL3, OPZX7 and OP24 only the rates change
- It is saved in the settings file. **It does not go into presets or DAW projects**

### Reducing the load

Settings for when the sound breaks up (from 4.5.0). **All of them are off by default**, and while
they are off everything sounds as before. They do not go into presets or DAW projects; they stay in
each PC's settings file.

#### Render voices on several CPU threads

Splits the voices being played (unison voices included) across several CPU threads. It helps with
patches that one CPU core cannot keep up with, such as FM with 8 unison voices.

- It is under "FM parameters". "**Threads**" on the right runs from 2 to the number of logical
  processors in the PC (32 at most; 4 by default)
- The sound does not change
- Every plugin with a sound source has it. On OP24V, it is "**CPU threads**" under "Load reduction"
  (1 and up; 1 by default)

:::caution
It helps when the PC's CPU has room to spare. When other software is already using nearly all of the
CPU, splitting the voices can make the sound **break up more, not less**. The smaller the audio buffer
(128 samples, for example), the more likely this is. If the sound breaks up, use a larger buffer, lower
the number of threads, or turn this setting off.
:::

#### Load reduction mode and Features on/off

These are under "Load reduction" on the plugins with OPZX7 or OP24 (2686V, 2686VLight, OPZX7S and
OP24V). They only apply while OPZX7 or OP24 is being played.

Features switched off under "**Features on/off**" are not played, whatever the patch says.

| Feature | What it covers |
| --- | --- |
| Envelopes other than AMP ENV | PITCH ENV, SSG SW ENV, SSG HW ENV, PARAM ENV[256], ALG ENV and so on |
| Sequencers | TAP AMP / PITCH / PARAM SEQUENCER |
| Modulators | WT PITCH MOD, WT AMP MOD |
| LFO | The channel's and the operators' LFOs |
| Unison | When off, one voice is played |

Turn on "**Load reduction mode**" and everything but Unison is switched off, and these limits apply
as well.

| Limit | Choices | Default |
| --- | --- | --- |
| Unison | 1, 2, 4, 8 | 2 |
| Poly | 2, 4, 6, 8, 10 | 6 |
| Rate | 55.5k, 48k, 44.1k, 32k, 22.05kHz | 44.1k |

:::caution
These two **change the sound**. We recommend turning them off when you render.
:::

#### Use GPU

Plays OPZX7 and OP24 voices on an NVIDIA RTX (20 series and later) to take load off the CPU. It
works on Windows and Linux. On a PC that cannot use it the switch is disabled, and the reason is
shown beside it.

- The output is delayed by one block. The delay is reported to the DAW, which lines playback up.
  Switching it on or off stops any notes being played
- The GPU plays voices that use nothing beyond AMP ENV, PITCH ENV, the algorithm, feedback, unison
  and pitch bend. Voices that use an LFO, other envelopes, sequencers, PCM, WT, PSG/SSG waves, the
  arpeggio, mono or a curve that is not linear are played on the CPU as before
- The difference in sound is too small to hear, but it is not exactly identical to the CPU's

## Wallpaper

You can set an image file under "Wallpaper file:" in "Wallpaper (main)" on the SETTINGS tab to change the plugin background.

You can also change the display mode of the image using the "Fit:" combo box.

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
