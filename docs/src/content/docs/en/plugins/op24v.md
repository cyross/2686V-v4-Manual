---
title: OP24V
description: What is in OP24V, and when to reach for it
sidebar:
  order: 6
---

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/logos/OP24V.png" alt="OP24V logo" width="128" height="128" />
	<figcaption>Logo</figcaption>
</figure>

Narrowed down to **the OP24 chip alone** (from 4.5.0). It is an FM chip of our own based on OPZX7, with
**24 operators**. You wire all of them yourself in a 24 × 24 algorithm matrix.

:::caution
OP24V is extremely demanding to run, so we recommend using it together with an NVIDIA GPU if possible
([The machine it runs on](#the-machine-it-runs-on)).
:::

## What the plugin looks like

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/plugin/OP24V.png" alt="OP24V, the whole window" width="1780" height="920" />
	<figcaption>The whole window</figcaption>
</figure>

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/about/OP24V.png" alt="OP24V ABOUT tab" width="492" height="660" />
	<figcaption>ABOUT tab</figcaption>
</figure>

## Channels it carries

| Channel | |
| --- | :---: |
| [OP24](/2686V-v4-Manual/en/chips/op24/) | ✔ |

What each channel holds is on its own page. The sections that turn up in the
same shape on every channel are collected under
[Shared sections](/2686V-v4-Manual/en/chips/common/).

## Curve editing (ADV)

**Available.**

See [Curve editing](/2686V-v4-Manual/en/chips/adv/) for the details.

## When to reach for it

- When OPZX7S's eight operators are not enough
- Building sounds close to additive synthesis, one overtone at a time
- Layering several FM patches into a single sound

If you would rather start from a built-in algorithm, or want something lighter to run,
[OPZX7S](/2686V-v4-Manual/en/plugins/opzx7s/) is the better fit.

## The machine it runs on

With this many operators it is heavier than the other plugins. If the sound breaks up, raise
"**CPU threads**" under "Load reduction" in SETTINGS, or turn on "**Use GPU**" if you have an NVIDIA RTX
([Reducing the load](/2686V-v4-Manual/en/guide/screen/#reducing-the-load)).

## Files

| What | Extension |
| --- | --- |
| Preset | `.op24v.json` |
| Parameter files | shared with the other plugins (those only OP24 uses: `.param.op24.json` for the channel, `.param.op24.op.json` for an operator, `.lfoOp24.json` for the LFO) |

OP24V cannot read OPZX7S's preset, channel or operator files, nor the other way round. The routing and FB amounts
alone can be exchanged with [ALG/FB files](/2686V-v4-Manual/en/reference/file-spec/algmatrix/).

For where the files live, see
[File formats and locations](/2686V-v4-Manual/en/files/format/).
