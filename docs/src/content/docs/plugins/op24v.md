---
title: OP24V
description: OP24V の構成と使いどころ
sidebar:
  order: 6
---

<figure class="shot shot--sm">
  <img src="/2686V-v4-Manual/logos/OP24V.png" alt="OP24V ロゴ" width="128" height="128" />
	<figcaption>ロゴ</figcaption>
</figure>

**OP24 音源だけ**に絞ったものです（4.5.0 から）。OPZX7 を元にした独自の FM 音源で、
オペレータは **24 個**。つなぎ方は 24 × 24 のアルゴリズムマトリックスで、すべて自分で組みます。

:::caution
非常に処理が重くなるため、できればNVIDIA系GPUとの併用を奨励いたします（[動かすマシンについて](#動かすマシンについて)）。
:::

## プラグイン表示

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/plugin/OP24V.png" alt="OP24V プラグイン全景" width="1780" height="920" />
	<figcaption>プラグイン全景</figcaption>
</figure>

<figure class="shot shot--sm">
	<img src="/2686V-v4-Manual/ui/about/OP24V.png" alt="OP24V ABOUTタブ" width="492" height="660" />
	<figcaption>ABOUTタブ</figcaption>
</figure>

## 収録しているチャンネル

収録しているチャンネルは以下のとおりです。

| チャンネル | |
| --- | :---: |
| [OP24](/2686V-v4-Manual/chips/op24/) | ✔ |

各チャンネルの中身は、それぞれのページを参照してください。どのチャンネルにも
同じ形で出てくる区分は [共通の区分](/2686V-v4-Manual/chips/common/) にまとめてあります。

## カーブ編集（ADV）

**使えます。**

詳しくは [カーブ編集](/2686V-v4-Manual/chips/adv/) を参照してください。

## こんなときに

- OPZX7S の 8 オペレータでは足りないとき
- 倍音を 1 本ずつ重ねるような、加算に近い音作りをしたいとき
- いくつかの FM の音色を、1 つの音に重ねたいとき

決まったアルゴリズムから選んで始めたいときや、軽く動かしたいときは
[OPZX7S](/2686V-v4-Manual/plugins/opzx7s/) が向いています。

## 動かすマシンについて

オペレータが多いぶん、ほかのプラグインより重くなります。途切れるときは、SETTINGS の
「負荷軽減設定」の「**CPUスレッド数**」を増やすか、NVIDIA の RTX があれば「**GPUを利用**」を
入れてください（[負荷を減らす](/2686V-v4-Manual/guide/screen/#負荷を減らす)）。

## ファイル

| 種類 | 拡張子 |
| --- | --- |
| プリセット | `.op24v.json` |
| パラメータファイル | ほかのプラグインと共通（OP24 だけのものは、チャンネルが `.param.op24.json`、オペレータが `.param.op24.op.json`、LFO が `.lfoOp24.json`） |

OPZX7S のプリセット・チャンネル・オペレータのファイルは、OP24V では読めません（逆も同じです）。つながりと
FB の量だけは、[ALG/FB のファイル](/2686V-v4-Manual/reference/file-spec/algmatrix/)で行き来できます。

置き場所は [ファイルの形式と置き場所](/2686V-v4-Manual/files/format/) を参照してください。
