---
title: What changed in v4.5.0
description: What's added and changed in 4.5.0
sidebar:
  order: 0
---

This page sums up the changes from 4.4.1 to 4.5.0. 4.5.0 adds **OP24V**, a new plugin that
carries only a 24-operator FM chip, and the **3D waveform view**, which shows the sound being
played in depth. Envelope **patterns** you can switch between, **PSG/SSG waves** for FM
operators, and settings that lighten the CPU load are new as well.

Every new item starts out unused, so **existing presets and DAW projects sound the same.**

## OP24V — a 24-operator FM synth

A plugin that carries only **OP24**, a chip of our own based on OPZX7. It has 24 operators, and
the algorithm is wired in a 24 × 24 matrix.

See [OP24V](/2686V-v4-Manual/en/plugins/op24v/) and the [OP24 channel](/2686V-v4-Manual/en/chips/op24/).

## 3D waveform view

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/wave3d_waterfall.png" alt="The 3D waveform view's waterfall" style="width:600px;" />
	<figcaption>3D waveform view (waterfall)</figcaption>
</figure>

A separate window that shows waveforms in depth.

- **Wavetable**: the slots of WT+, ADPCM+ and so on, side by side
- **Waterfall**: how the level at each frequency of the sound being played changes
- **3D scope**: how the shape of one cycle of the sound being played changes

See [3D waveform view](/2686V-v4-Manual/en/guide/screen/#3d-waveform-view).

Applies to: all plugins with a sound source (not 2686VFX)

## Build process preview

- **You can choose how it is drawn.** "Draw" offers 2D (amplitude), 2D (frequency), Waterfall,
  3D scope (amplitude) and 3D scope (frequency)
- Point at a line to see the value there
- It can be operated with [keys](/2686V-v4-Manual/en/reference/shortcuts/#build-process-preview) such as space and the arrows
- **HEADROOM** joins the "Process" row, so you can build without it
- 240 is added to FPS
- SETTINGS lets you choose the window's wallpaper, and whether it plays as soon as it is built
- On OPZX7S, operators that do not reach the output through the algorithm are not built, and
  their frames say so
- **Several windows can be open at once.** Each has its own "Draw" setting, so amplitude and frequency
  can be compared side by side. Titles end with a number in the order they were opened ("[1]", "[2]"
  and so on). "**Close all previews**" closes them together

See [Build process preview](/2686V-v4-Manual/en/guide/screen/#build-process-preview).

Applies to: all plugins with a sound source (not 2686VFX)

## The "3DV", "Stages" and "Close" buttons

Three buttons sit to the right of the MIDI lamp at the bottom left: "3DV" opens and closes the 3D
waveform view, "Stages" opens a build process preview, and "Close" closes every open one. They are
there in the smaller views too.

Applies to: all plugins with a sound source (not 2686VFX)

## File browser

- You can choose **how the row previews are drawn** (the same five as "Draw" in the build process preview)
- You can choose the **row height**, from five sizes or as a number from 49 to 400 px
- 240 is added to FPS
- File and folder names are shown in larger text
- When saving, the name field holds only the name, and the extension is shown to its right
- A "Channel label" column shows the label in each channel parameter file
- Only the previews built the current way are kept, one per file
- When saving, **clicking** a file in the list puts its name in the name field
- When a search takes a while, "Searching" covers the list. The plugin no longer freezes while searching

See [The file picker](/2686V-v4-Manual/en/guide/screen/#the-file-picker).

Applies to: all plugins with a sound source (not 2686VFX)

## The `*` on the preset name

Changing a parameter puts a `*` in front of the preset name. It goes away when you save the preset or
export a channel parameter file (in 2686VFX, the FX parameter file), and when the undo history becomes
empty.

See [unsaved changes](/2686V-v4-Manual/en/guide/screen/#the--on-the-preset-name--unsaved-changes).

Applies to: all plugins (2686VFX shows it in the mini player and minimum views only)

## The operator wave "73 ★★ PSG/SSG"

FM operators can use waves that sound the way the SSG channel does (square, or triangle and saw,
plus noise). See [PSG/SSG waves](/2686V-v4-Manual/en/chips/opzx7/#psgssg-waves).

Applies to: 2686V, 2686VLight, OPZX7S and OP24V

## "Fixed speed", "Tone mode" and "1 sec mode" for PCM

| Item | What it does |
| --- | --- |
| **Fixed speed** | Plays the material at its own speed whatever key is pressed (operators only) |
| **Tone mode** | Treats the material as one cycle of a tone and repeats it at the pitch of the key. Seven ways to **fit** long material |
| **1 sec mode** | Fits the cut-out range into a one-second sound before playing it |

See [OPZX7S](/2686V-v4-Manual/en/chips/opzx7/#fixed-speed), [ADPCM](/2686V-v4-Manual/en/chips/adpcm/#tone-mode) and
[ADPCM+](/2686V-v4-Manual/en/chips/adpcmplus/#tone-mode).

Applies to: OPZX7 and OP24 operators, ADPCM (PCM on 86V) and ADPCM+

## "Patterns" for envelopes and sequencers

Hold up to 32 sets of settings and switch between them with **PATTERN** while playing. It can be
automated too.

The sections that have them are SSG HW AMP / PITCH ENV, SSG SW AMP / PITCH ENV[256],
TAP AMP / PITCH SEQUENCER and UNISON/HARMONY. See [Patterns](/2686V-v4-Manual/en/chips/common/#patterns).

Applies to: all plugins with a sound source (not 2686VFX)

## "Labels" to tell things apart

Operators, RHYTHM pads, WT+ / ADPCM+ slots and the waves of WT AMP / PITCH MOD can each be given a
name of your own. Frames and lists of waves show it as "number: label". Loading a file into a pad or
a wave slot names it after the file. In the algorithm diagram and matrix, hover to see them.

**Channels themselves** can have a label too, in the field below the preset name.

**Wave memory (WT and WT2), effects, the FX order and sections** can be labelled as well. These also
remember the last file loaded or saved, and show "label(file name)" when you hover. Loading a file asks
whether to switch to the file's label (or its file name if it has none).

See [Labels](/2686V-v4-Manual/en/guide/screen/#labels--names-to-tell-things-apart).

Applies to: all plugins with a sound source. The labels for effects, the FX order and sections are in
2686VFX too

## "AL" in AMP ENV

Sets the level the attack climbs to. It only applies with **USE AL** on. See
[AMP ENV](/2686V-v4-Manual/en/chips/common/#amp-env).

Applies to: the AMP ENV of channels and RHYTHM pads, and of OPZX7 and OP24 operators

## "OP STEREO", which places operators left to right and front to back

Each operator can have its own left-right (**PAN**) and front-back (**DEPTH**) position in metres, set in the new
**PANNER** section of the operator settings. The farther away, the quieter and duller.
With **USE WIDTH** on, the source can have a width (**WIDTH**) too.

- It only works while **OP STEREO** in PANPOT is on
- It applies only where a carrier is output; modulation stays mono
- **STEREO PAN** / **STEREO DEPTH** / **STEREO WIDTH** were added to the TARGET of PARAM ENV and TAP PARAM SEQUENCER
- (1) and (2) in the build process preview also draw L / M / R on top of each other while OP STEREO is on

See [PANNER](/2686V-v4-Manual/en/chips/opzx7/#panner).

Applies to: 2686V, 2686VLight, OPZX7S and OP24V

## The algorithm matrix dialog

- The matrix is now wired in a dialog opened with "**Edit**", with buttons that switch many boxes at once
- The operator diagram in the main group takes a height that suits the routing
- The routing and the FB amounts can be read from and written to a file (`.algmatrix`)

See [The algorithm matrix](/2686V-v4-Manual/en/chips/opzx7/#the-algorithm-matrix).

Applies to: 2686V, 2686VLight, OPZX7S and OP24V

## The operator copy dialog

Pick any number of source and destination pairs, and copy whole operators or just one section in
one go. See [The copy dialog](/2686V-v4-Manual/en/chips/common/#the-copy-dialog).

Applies to: all plugins with an FM chip

## Saving and loading the MIDI settings

The MIDI section gains "Import", "Export", "Save as Default" and "Load Default". The defaults are
used from the next start. See [MIDI](/2686V-v4-Manual/en/chips/common/#midi).

Applies to: all plugins with a sound source (not 2686VFX)

## Lightening the CPU load

OPZX7 is lighter to run. Operators that do not reach the output are not calculated, so the
default patch takes about half the work. The sound does not change.

SETTINGS gains these options, all off by default.

| Setting | What it does | Applies to |
| --- | --- | --- |
| **Render voices on several CPU threads** | Splits the voices being played across CPU threads | all plugins with a sound source ("CPU threads" on OP24V) |
| **Load reduction mode** / **Features on/off** | Limits the features used and the number of voices | plugins with OPZX7 or OP24 |
| **Use GPU** | Plays voices on an NVIDIA RTX (Windows and Linux) | plugins with OPZX7 or OP24 |

See [Reducing the load](/2686V-v4-Manual/en/guide/screen/#reducing-the-load).

## Matching FM rates and DT to the hardware

Turn on "**Match FM rates and DT to the hardware**" in SETTINGS and the length of RR 0 and 1 and
of the fastest rates, and the direction and amount of DT on OPNA and OPN and of DT1 on OPM, take the hardware's
values (off by default). See [Hardware rates and DT](/2686V-v4-Manual/en/guide/screen/#hardware-rates-and-dt).

Applies to: all plugins with a sound source (not 2686VFX)

## The SETTINGS tab

Items are now grouped into major categories and scroll vertically, and their names are shorter.
See [SETTINGS](/2686V-v4-Manual/en/guide/screen/#settings).

Toggle alignment now defaults to "Left" (it was centred before; a value chosen in the settings
file is kept).

Applies to: all plugins

## Pastel colours

The default colours of buttons, tabs and section names are now soft pastels. The hues are unchanged,
and the text is off-black throughout. Off-black is now a deeper `#010405`.
**Colour settings you have saved still work as they are.**

Applies to: all plugins

## Colour templates and opacity

- At startup, **21 colour templates** are made in `CustomizeColorSettings` in the `2686V` folder. Pick
  one with "Load" in COLORS and the whole screen changes colour. See
  [Colour templates](/2686V-v4-Manual/en/reference/colors/#colour-templates)
- The colour editor gains an **Alpha (opacity)** slider. See [Opacity](/2686V-v4-Manual/en/reference/colors/#opacity)

Applies to: all plugins

## Colours loaded at startup

`init_colors.ccolor.json`, directly under the `2686V` folder, is now read at every start. If it is
missing, it is made from the current colours. See
[Colours loaded at startup](/2686V-v4-Manual/en/reference/colors/#colours-loaded-at-startup).

Applies to: all plugins

## Toggles as ON/OFF switches

Toggles are now ON/OFF switches with a knob instead of check boxes. The knob is on the **left for ON
and on the right for OFF**. Buttons such as the graph buttons (AMP, PIT and so on) are now square buttons
that light up as a whole. See [ON/OFF switches](/2686V-v4-Manual/en/guide/screen/#onoff-switches).

Applies to: all plugins

## One look for the controls

- **Sliders** — the zoom, key and colour sliders and the like now match the parameter sliders
- **Combo boxes, popup menus and buttons** — the shadow and the black outline are gone, and they share
  one shape and set of colours on every screen. Buttons placed side by side are joined and divided by
  a black line. You can change the colours too. See
  [Combo boxes, menus and buttons](/2686V-v4-Manual/en/guide/screen/#combo-boxes-menus-and-buttons)
- **The buttons at the top right** — a little smaller, and packed to the right
- **TARGET** — the gap before the name of an operator or pad is closed up

Applies to: all plugins (TARGET: tabs with operators or pads)

## A tidier screen

- Groups (frames) can be **hidden** by right-clicking their heading
- Sections can be opened and closed together from a **checklist**
- Blocks inside a section are shown and hidden with "**SHOW xxx**" / "**HIDE xxx**" buttons. They
  start out hidden
- **Clicking a list** of waves, rates, levels or sets makes the slot or step you clicked the
  TARGET (R.TARGET, L.TARGET, S.TARGET)

See [Hiding groups and opening sections together](/2686V-v4-Manual/en/guide/screen/#hiding-groups-and-opening-sections-together).

Applies to: hiding groups and the checklists, all plugins; the rest, all but 2686VFX

## FX in a single "Effects" group

The separate frames for each effect are now one group. The effects' sections are listed **in the
order they run**, and rearrange on the spot when you change the order. "Effector" is now called
"**Main**". Loading an order can also pick `.2fx`, `.2fx.json` and `.2fx.yaml` besides `.fxo`. See [About FX](/2686V-v4-Manual/en/fx/).

Applies to: all plugins

## Fixes

- In the SSG DUTY section, the PRESET shown and the duty cycle that sounded were one step apart.
  "1: 7:9 (43.75%)" was added, making nine, and the names now match. Saved patches sound the same
- Waveforms in the build process preview and the file browser looked clipped at ±1
- While the file browser was building previews, the build process preview could be built with a
  different sound
- The files that keep the file browser's previews kept growing in number
- Pressing **Esc** while the file browser was building previews could crash the plugin. Closing the
  plugin window partway could also leave the sound changed
- Building previews in the file browser emptied the undo history
- Previews in the file browser could be built from a sound that did not match the file. Previews built so
  far are no longer used, so build them again
- A change could not be undone for up to about half a second after it was made
- Changes made one after another, or a tab switch and a change, could be undone together as one step
- After changing the number of patterns, undo sometimes had to be pressed twice
- After undo or redo, the pad and operator graphs kept showing the previous value
- Writing out parameters could double the extension and make the file name longer
- With many sections open, you could not always scroll to the very bottom
- OPZX7's operator copy could not choose OP7 and OP8
