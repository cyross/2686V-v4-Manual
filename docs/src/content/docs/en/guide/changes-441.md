---
title: What changed in v4.4.1
description: What's added and changed in 4.4.1
sidebar:
  order: 0
---

This page sums up the changes from 4.4.0 to 4.4.1. 4.4.1 makes the **build process preview**
added in 4.4.0, and the file browser's row previews, **easier to use**. The build process
preview can now be built automatically, and the file browser's row previews can be set up.
The view zoom now runs from x0.1 to x32 everywhere.

All of these **change only what you see**. Existing presets and DAW projects sound the same.

## The build process preview can be built automatically

Until now it was built only when "Generate" was pressed. With auto-generate on, it builds while
the window is open, once you stop editing parameters and the **wait time** has passed.

- It only presses "Generate" for you; it does not redraw while notes play (it is not real-time)
- Nothing is built while the window is closed
- When the window opens, it builds straight away if anything has been edited. The first time it
  is opened after start-up (after the DAW is launched), it builds even if every parameter is
  still at its initial value, so you can see the sound as it starts
- Edits are taken from parameters (including DAW automation), changes that go on the undo
  history (such as step tables) and this window's note pattern (key, tempo, beat, bars, key-on
  interval, note, release, processing and mixed pads). Nothing is built while a control is held
  with the mouse
- While it builds, the window is covered by a loading screen (bouncing bars and "Building the
  waveform…")

The "**Auto-generate the build process preview**" row in SETTINGS turns it on or off (on by
default) and sets the wait time (0.1 to 5.0 seconds, 1.0 by default). Both are saved to the
settings file (`stageAutoGenerate` / `stageAutoInterval`).

See [Build process preview](/2686V-v4-Manual/en/guide/screen/#build-process-preview) for details.

Applies to: all plugins with a sound source (not 2686VFX)

## The build process preview has been rearranged

- The **playback row** (pause, seek bar and so on) **has moved below the "Processing" row**
  (below the scroll bar when one is shown)
- Off-white horizontal dividers run below the first row ("Generate" and so on) and below the
  "Processing" row (colour `GenWave.GroupDivider`). Another runs above the "Build process
  preview" heading in the editor's right-hand column
- The "Interval" heading on the second row is now "**Key-on interval**" (the same name as in the
  file browser)
- Key-on interval and note now also offer **8, 4 and 2 whole notes**. Keys are released after
  30 seconds at most (the note pattern's limit)
- The vertical zoom now has a "**View zoom**" heading and runs from **x0.1 to x32**
  (see [View zoom choices](#view-zoom-choices))
- **The window is no longer always on top.** To keep it on top, turn on "**Keep the build
  process preview window always on top**" in SETTINGS (off by default; applies straight away to
  an open window; saved to the settings file as `stageAlwaysOnTop`)

## The file browser's row previews can be set up

A single row sits below the "Folder…" row (below the "Name" row when saving).

| Group | Choices |
| --- | --- |
| How they are built | Tempo (DAW sync is available; not in the standalone app), bars (1 to 16), key-on interval (how often keys are pressed), note length (how long they are held) and key (C3 by default) |
| How they are shown | Cycles (how many cycles each box shows: 1, 2, 5 or 10), view zoom (x0.1 to x32) and FPS (15, 30, 60 or 120; 30 by default) |

- Key-on interval and note length run from 8, 4 and 2 whole notes, through whole notes, down to
  32nd notes, and can be triplets or dotted (both are quarter notes, with triplet and dotted off,
  by default). The time signature is 4/4 (the DAW's with DAW sync)
- Keys are released after 30 seconds at most, and a preview is never longer than 60 seconds
- This replaces the fixed "**one A2 note for 10 seconds**" (by default: 120 BPM, one bar of four
  quarter notes)
- **Previews are kept separately for each way of building them.** Changing it switches to the
  previews built that way ("Not built" if there are none). **Previews kept by earlier versions
  are not used, so build them again**
- The view zoom applies to every row; each row's own box still works
- Shared by every folder and saved to the settings file (`browserBpm`, `browserBars`,
  `browserMidiNote`, `browserCycles`, `browserZoom`, `browserFps` and so on)

Other changes:

- The "Pause all" button is now a symbol (**■**, or **▶** while paused), with the words in its
  tooltip
- A new **<<** button to its left rewinds every preview to the start (paused ones stay paused,
  showing the first frame)
- The cycle buttons that sat to the right of "Pause all" have moved into this row as "Cycles"

See [The file picker](/2686V-v4-Manual/en/guide/screen/#the-file-picker) for details.

Applies to: all plugins with a sound source (not 2686VFX)

## The file browser can build previews when a folder is opened

When a folder is opened and any of its parameter files has no preview, it builds all of them
(even if some already exist).

Turn on "**When the file browser opens a folder, build all previews if any are missing**" in
SETTINGS. It is off by default and saved to the settings file (`browserAutoGenerate`).

## The parameter graphs' horizontal zoom now starts at x0.1

- Values **below x1** have been added to the existing x1 to x32. Below x1 the graph is drawn
  squeezed towards the left of the frame (the scroll bar does not move)
- The **row of x1 to x32 buttons is now a drop-down list**, with the same choices as
  [View zoom choices](#view-zoom-choices). It starts at x1
- The knob on the left runs from x0.1 to x32 with x1 in the middle. A value set with the knob
  that is not one of the choices is shown in the list box as it is

Applies to: all plugins with a sound source (not 2686VFX)

## View zoom choices

The build process preview's and the file browser's view zoom, and the parameter graphs'
horizontal zoom, all choose from the same list. Each starts at x1, and the mouse wheel steps
through the choices one at a time.

| Range | Choices |
| --- | --- |
| Below x1 | x0.1, x0.125, x0.167, x0.2, x0.25, x0.3, x0.333, x0.4, x0.5, x0.6, x0.625, x0.667, x0.7, x0.75, x0.8, x0.833, x0.875, x0.9 |
| x1 and above | x1 to x8 (in steps of 1), x12, x16, x24, x32 |

## Fixes

- The file browser's row previews now record the sample rate after thinning correctly. The
  waveform was 44.1 kHz taken every third sample (14.7 kHz) but recorded as 16 kHz, so it looked
  about 8% too short and its cycles were slightly off
- The version shown in the ABOUT tab and elsewhere was still 4.3.0 (it was not raised for 4.4.0)
