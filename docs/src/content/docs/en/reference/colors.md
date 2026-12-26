---
title: Choosing colours
description: The names and palettes behind the COLORS tab
sidebar:
  order: 4
---

The **COLORS** tab lets you change each colour the interface uses. There are
four ways to pick one.

| Method | What it is |
| --- | --- |
| RGB | by red, green and blue values |
| HSV | by hue, saturation and value |
| Colour name | pick from a list of names |
| Palette | pick from what a real machine could display |

Whichever you use, the result is the same single colour. **One button puts the
defaults back.**

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/colour_dialog.png" alt="The Change colour dialog" />
	<figcaption>Double-click a row to open "Change colour"</figcaption>
</figure>

## Opacity

The **alpha** slider at the bottom sets how opaque the colour is (from 4.5.0). Values are hexadecimal:
`FF` is opaque and `00` is transparent. The lower the value, the more the colour behind shows through.

In the eight digits shown at the top, the first two are alpha and the rest are red, green and blue.
Colours written in a file with six digits and no alpha are read as opaque (`FF`).

## Colour names

The list of names comes from two places.

### Names given by this plugin

The eight colours the interface is built on. They are the place to start if you
want to shift the overall feel.

| Name | Where it's used |
| --- | --- |
| `OffWhite` | the light base |
| `OffBlack` | the dark base |
| `BorderGray` | outlines |
| `ShadowGray` | shadows |
| `SliderBarBlue` | slider bars |
| `DialogOkBackBlue` | the confirm button in dialogs |
| `MikuPink` | the lamp on an open category |
| `MikuBlack` | the lamp on a closed category |

:::note
The last two trace the colours of Hatsune Miku's hair clip and headphones. They
are used for the lamps on the category headings.
:::

### JUCE colour names

Widely used names like `aliceblue` and `tomato` are available too. There are
many of them, so narrowing by name is usually faster than scrolling the list.

Where both sources name the same colour, **the name given by this plugin wins**.

## Palettes

These list only the colours a machine of the era **could actually display**. Use
them when you want the look of that machine.

| Machine | How its colours are built |
| --- | --- |
| **88** | 3 bits each of R, G and B |
| **PCE** | 3 bits each |
| **MD** | 3 bits each, but the steps are not evenly spaced |
| **98** | 4 bits each |
| **X68K** | 5 bits each plus 1 bit of brightness |

They are ordered by how few colours they have. **The MD is the odd one
out**: its steps are not evenly spaced, so despite also being 3-bit it produces
different colours from the other two. The hardware worked that way, and this
reproduces it.

## Loading only some colours

When loading a colour file, you can read **only the checked colours** (from 4.4.0). This helps
when you want to borrow just a few colours from someone else's scheme.

| Control | What it does |
| --- | --- |
| Load | Each row's check. Load reads only the checked colours; unchecked ones keep their current value |
| Check all / Uncheck all | Switch every row shown on or off at once (only the matching rows while searching) |
| Wildcard | When on, a check applies to every item with the same parent (`Category.ContentBg` applies to `Category.*`, `LevelMeter.Bar.Low` to `LevelMeter.Bar.*`) |
| Search | Filters the rows by item name. The `*` and `?` wildcards work too (e.g. `LevelMeter.Bar.*`) |
| Clear | Empties the search box and shows every row |

- Checked colours missing from the file are reset to their defaults
- The checks are kept until the window is closed. They are not saved

## Colour templates

At startup, **21 templates** are made in the colour settings folder (`CustomizeColorSettings` in the
`2686V` folder by default) (from 4.5.0). Pick one with "Load" and the whole screen changes colour.

| File (`.ccolor.json`) | Scheme |
| --- | --- |
| `default_colors` | The defaults. Use it to go back |
| `vivid` | The default hues, more vivid |
| `win95_sys` / `win11_sys` / `mac_sys` | Colours used by those operating systems |
| `web` | The standard web colours |
| `red` / `blue` / `green` / `yellow` / `pink` / `purple` | Built around that colour |
| `vivid_red` / `vivid_blue` / `vivid_green` / `vivid_yellow` / `vivid_pink` / `vivid_purple` | Vivid versions of those six |
| `high_contrast` | Stronger light and dark |
| `monochrome` | Greys only |
| `mono` | Greys only, with even stronger light and dark |

- A file is made **only when it is missing**. If you delete one, it is made again at the next start
- **Files you have edited are never overwritten.** Untouched ones are remade when a new version of the
  plugin changes the colours
- Uncheck a colour's Load box before loading to keep that colour as it is

## When changes show up

Colours copied into components (button backgrounds, text and so on) take effect when the window is
reopened. Colours read on every paint, such as graphs, change at once.

In 4.4.0, colours that used to be written directly into components and could not be changed became
COLORS items too (`Header.*`, `Scope.*`, `FmEnvGraph.*`, `CurveGraph.*`, `AlgRouting.*`, `TabBar.*`
and so on).

## Colours loaded at startup

`init_colors.ccolor.json`, directly under the `2686V` folder, is read at every start (from 4.5.0).
Put a colour scheme you like there under this name, and every plugin starts with it.

- If it is missing, it is made from the current colours. This file holds **every colour**
- If it was made automatically and you have not edited it, it is remade when a new version changes the colours
- You can also copy one of the [colour templates](#colour-templates) and rename it to this
- If the default settings file (`init.settings.json`) has colours in it, **those take priority**
- While this file exists, the colours in it stand in for the defaults. To start with the original
  colours again, delete the file

## How the setting is kept

Colours you change are saved to a file and are still there next time. They are
separate from presets, so **loading a preset does not change your colours**.

For where the file lives, see
[File formats and locations](/2686V-v4-Manual/en/files/format/).
