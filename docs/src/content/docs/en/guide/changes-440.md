---
title: What changed in v4.4.0
description: What's added and changed in 4.4.0
sidebar:
  order: 0
---

This page sums up the changes from 4.3.0 to 4.4.0. 4.4.0 adds **more ways to see the sound**:
level meters for the output, vertical zoom for the oscilloscopes, and a window that lays out,
stage by stage, how the waveform is built inside the sound source. It also widens the set of
colours COLORS can change.

**All of these change only the display.** Existing presets and DAW projects sound unchanged.

## Level meters

The level of the output (after the FX) is shown between the wallpaper and the on-screen
controls: a spectrum (level per frequency band) on the left and the L / R levels at the right edge.

- In the full view they fill the bottom 3/4 of the tab content area (not the FX column). The mini
  player and the minimum view show them inside their own frames at the same proportion
- The style can be **LED, bar or line**, or one of **80s-90s 01 to 04**, which recall the displays
  of audio gear from that era. The spectrum has 16 or 32 bands, and peak hold can be switched on and off

| Style | Look |
| --- | --- |
| 80s-90s 01 | Rows of round blue LEDs; lit ones glow |
| 80s-90s 02 | Striped columns, pink at the base and light blue at the top, narrowing into the distance over a floor grid |
| 80s-90s 03 | Wide, thin segments like a vacuum fluorescent display, with dotted scales between the columns |
| 80s-90s 04 | Columns packed with fine white dots, with scale dots and a red mark at both ends |

The "level meter" row in SETTINGS chooses whether to show them, the rate (15 to 120 FPS, 15 by
default), the style, the number of bands and peak hold. Each style has its own colours in COLORS,
and the L / R columns can be coloured separately from the spectrum.

See [Level meters](/2686V-v4-Manual/en/guide/screen/#level-meters) for details.

Applies to: all plugins (including 2686VFX)

## Vertical zoom for the real-time oscilloscopes

**0.1x to 16x**, with L / M / R always sharing the same zoom. When it is not 1x, the zoom is shown
in the top right of each scope.

- In the full view, change it with "V zoom" under the waveform preview heading (double-click for 1x)
- In any view, turning the mouse wheel over a scope also changes it
- Saved in the settings file (`scopeZoom`)

Applies to: all plugins

## The "Build process preview" window

**The generated waveform preview has moved into this window.** The "Preview build process"
button under the oscilloscopes (or **Ctrl** + **M**) opens a separate window that shows, stage by
stage, how the waveform is built inside the sound source.

| Row | What it shows |
| --- | --- |
| Row 1 | For FM, each operator before modulation; for RHYTHM, each pad; otherwise the sound before processing |
| Row 2 | FM only. Each operator after modulation |
| Row 3 | (1) Raw (2) after the processing inside the sound source (3) after unison (4) after CHIP DAC (5) after FX (final) |

- Set the note pattern (key, tempo, beat, bars, interval, note) and press "Generate". No sound is played
- "Process" switches groups such as envelopes and LFOs off for the build. They are off only in this
  window; the patch does not change
- With "Include last release" off, the result is cut at exactly the length of the bars, so looped
  playback has no gap at the seam
- The window can be resized. The wave frames grow and shrink with it, down to half their initial
  width and height

See [Build process preview](/2686V-v4-Manual/en/guide/screen/#build-process-preview) for details.

Applies to: all plugins with a sound source (not 2686VFX)

## COLORS can limit which colours are loaded

When loading a colour file, you can read **only the checked colours**. Unchecked ones keep their
current value.

- Choose with each row's "Load" check. "Check all" / "Uncheck all" switch every row shown at once
- With "Wildcard" on, a check applies to every item with the same parent
- "Search" filters the rows by item name (`*` and `?` work too). "Clear" next to it empties it

See [Choosing colours](/2686V-v4-Manual/en/reference/colors/#loading-only-some-colours) for details.

## Colours that COLORS could not change can now be changed

Colours written directly into components were collected and turned into COLORS items. The
defaults are unchanged.

New items include the top-row buttons (`Header.*`), the real-time oscilloscopes (`Scope.*`), the FM
envelope graphs (`FmEnvGraph.*`), the ADVANCED curves (`CurveGraph.*`), the algorithm diagram and
matrix (`AlgRouting.*`), the tabs (`FxTab.*`, `PresetTab.*`, `SettingsTab.*`, `AboutTab.*`,
`TabBar.*`) and the WT custom wave (`WtCustom.*`).

Colours copied into components (button backgrounds, text and so on) take effect when the window is
reopened. Colours read on every paint, such as graphs, change at once.

## Fixes to where the sound is playing on the graphs

- **A divider is now always drawn where the key is released.** With SR set in the FM AMP ENV, or an
  infinite loop in Rich Mode on the step envelopes, there was no line at the release point
- **The sustain fill now runs from the start of the sustain to where the key is released.** It used
  to fill the whole sustain section, so when the release point sat partway through it (as with SR on
  the FM chips), the part after the release was filled too

Applies to: all plugins

## Bug fixes

- Saving from the file list after double-clicking an existing file no longer doubles the extension
  (e.g. `abc.ccolor.ccolor.json`)
