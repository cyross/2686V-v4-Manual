---
title: About FX
description: The chain of effects, and what every one of them shares
sidebar:
  order: 0
---

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/fx_pane.png" alt="The FX pane" style="width:300px;" />
	<figcaption>The FX pane</figcaption>
</figure>

**FX** is where the sound gets processed after the chips have made it. On the
instruments it is not a tab — it sits **in a pane down the right-hand side**,
always visible. In 2686VFX it is the whole plugin, applied to whatever audio
you feed it.

## How the screen is laid out

From 4.5.0 the effects sit in a single "**Effects**" group. Each effect has a section, listed from the top **in
the order they run**; change the order and they rearrange on the spot. The sections all start folded. Click a
heading to open one.

The bypass for the whole chain, the parameter reset, the order and so on are in "**Main**" ("Effector" up to
4.4.1). On the instruments it is the top section of the "Effects" group; on 2686VFX, the leftmost frame.

## The effects

| Effect | What it does |
| --- | --- |
| [Filter](/2686V-v4-Manual/en/fx/filter/) | Cuts above or below a frequency you choose |
| [3-band EQ](/2686V-v4-Manual/en/fx/eq3band/) | Raises or lowers the low, middle and high |
| [Tremolo](/2686V-v4-Manual/en/fx/tremolo/) | Wobbles the level |
| [Vibrato](/2686V-v4-Manual/en/fx/vibrato/) | Wobbles the pitch |
| [Bit crusher](/2686V-v4-Manual/en/fx/bitcrusher/) | Coarsens with bit depth and decimation |
| [Delay](/2686V-v4-Manual/en/fx/delay/) | Holds the sound back and repeats it |
| [Reverb](/2686V-v4-Manual/en/fx/reverb/) | Adds the sound of a space |
| [SFC echo](/2686V-v4-Manual/en/fx/sfc-echo/) | The hardware echo, shaped by coefficients |
| [PCM bit crusher](/2686V-v4-Manual/en/fx/pcm-bitcrusher/) | Coarsens on the instruments' QUALITY steps (**2686VFX only**) |
| [Noise reduction](/2686V-v4-Manual/en/fx/noise-reduction/) | QUALITY(PCM)'s gate and high cut (**2686VFX only**) |

2686VFX has one more: [modulating the output](/2686V-v4-Manual/en/fx/mod/). It takes the
envelopes and LFO the instruments carry per note, and applies them to the audio
coming in.

The plugin itself is introduced on
[2686VFX (the effect)](/2686V-v4-Manual/en/plugins/fx-plugin/).

## What every effect has

| Knob | What it does | Default |
| --- | --- | --- |
| **Bypass** | Switched on, the effect is taken out of the chain | on (not applied) |
| **MIX** | Blend of dry and effect. 0.0 is dry, 1.0 is effect only | 0.0 |

**Every effect starts bypassed with MIX at 0.0.** Switch bypass off, raise MIX,
and then reach for the other knobs. Switching bypass off on its own changes
nothing.

There is also a **bypass** for the whole chain
([`FX_BYPASS`](/2686V-v4-Manual/en/reference/automation/fx/#fx-bypass), default off). Use it to
pull every effect out at once and hear the dry signal for comparison. In
2686VFX it skips the output modulation and LEVEL too, returning the input
untouched.

2686VFX also has **LEVEL** below it
([`FX_LEVEL`](/2686V-v4-Manual/en/reference/automation/fx-plugin/#fx-level), 0.0 to 10.0, default 1.0)
sets the output level as a multiplier; 1.0 leaves it unchanged. It works like a
channel's LEVEL: STEPS picks the step size, and the N button shows the row of
buttons that move the value.

**Parameter reset** returns every knob in this section to its default.

## The order they run in

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/fx/fx_order.png" alt="FX order" style="width:400px;" />
	<figcaption>FX order</figcaption>
</figure>

Effects run from the top down. **Distorting and then adding space** sounds
nothing like **adding space and then distorting**.

You can reorder them under **Main**. Exporting the order gives you a
`.fxo.json` file. Loading can also pick `.2fx`, `.2fx.json` and `.2fx.yaml` (from 4.5.0). If the file
does not hold an order, you are told so and nothing changes.

:::note[Stored by name]
The order file stores effects **by name**, not by position. Move a file between
plugins that carry different numbers of effects and nothing shifts into the
wrong slot — names the plugin does not know are simply skipped.
:::

## Labels

The effect settings and the processing order can each have a [label](/2686V-v4-Manual/en/guide/screen/#labels-that-remember-a-file) (from 4.5.0). It also remembers
the last file loaded or saved, shown when you hover over the field.

## Files

| What | Extension | Spec |
| --- | --- | --- |
| Effect settings | `.2fx.json` | [Effect settings](/2686V-v4-Manual/en/reference/file-spec/2fx/) |
| Processing order | `.fxo.json` | [Effect order](/2686V-v4-Manual/en/reference/file-spec/fxo/) |

## Automation

Every knob can be driven from the DAW. The lists are under
[FX](/2686V-v4-Manual/en/reference/automation/fx/) (on the instruments) and
[2686VFX](/2686V-v4-Manual/en/reference/automation/fx-plugin/).
