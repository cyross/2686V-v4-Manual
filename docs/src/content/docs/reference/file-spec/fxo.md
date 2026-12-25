---
title: エフェクトの順番
description: .fxo.json の中身
sidebar:
  order: 51
---

FX を掛ける順番だけを持つファイルです。

| | |
| --- | --- |
| **拡張子** | `.fxo.json` / `.fxo.yaml` |
| **表記（format）** | `fxOrder` |
| **版（version）** | `1` |
| **書き出し・読み込み** | FX の Order の [EX] / [IM] |

読み込むときは `.2fx`・`.2fx.json`・`.2fx.yaml` も選べます（4.5.0 から）。中身がエフェクトの順番で
なければ、知らせるだけで何も変えません。

## かたち

```json
{
  "format": "fxOrder",
  "version": 1,
  "values": {
    "order": [
      "filter", "eq3b", "tremolo", "vibrato",
      "modernBitCrusher", "delay", "reverb", "sfcEcho"
    ]
  }
}
```

## 名前

| 名前 | 効果 |
| --- | --- |
| `filter` | フィルター |
| `eq3b` | 3 バンドイコライザー |
| `tremolo` | トレモロ |
| `vibrato` | ビブラート |
| `modernBitCrusher` | ビットクラッシャー |
| `delay` | ディレイ |
| `reverb` | リバーブ |
| `sfcEcho` | SFC エコー |
| `pcmBitCrusher` | PCM ビットクラッシャー（**2686VFX だけ**） |
| `noiseReduction` | ノイズリダクション（**2686VFX だけ**。3.6.3 から） |

**番号ではなく名前で持ちます。** 効果の数が違うプラグイン同士でも、位置が
ずれて別の効果として読まれることがありません。

知らない名前は読み飛ばされ、書かれていない効果は後ろへ回されます。
2686VFX で書いたファイルを音源側で読んでも壊れません。

## ラベル

`values` に、[ラベル](/2686V-v4-Manual/guide/screen/#ファイルの名前を覚えるラベル)と、最後に読み書きしたファイルの名前が入ります（4.5.0 から）。

| 鍵 | 型 | 内容 |
| --- | --- | --- |
| `FX_ORDER_LABEL` | 文字 | FX の順番のラベル。64 文字まで |
| `FX_ORDER_FILENAME` | 文字 | ファイルの名前（拡張子まで） |

置き場所は [ファイルの形式と置き場所](/2686V-v4-Manual/files/format/) を参照してください。
