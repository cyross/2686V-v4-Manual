---
title: プリセット
description: .2686v.json などの中身
sidebar:
  order: 54
---

プラグイン全体の状態を保存したものです。チャンネルの設定だけでなく、
選んでいるチャンネル・エフェクト・カーブ・音声ファイルの場所まで含みます。

| プラグイン | 拡張子 |
| --- | --- |
| 2686V | `.2686v.json` |
| 2686VLight | `.2686vl.json` |
| 26V | `.26v.json` |
| 86V | `.86v.json` |
| OPZX7S | `.opzx7s.json` |
| OP24V | `.op24v.json` |

表記（format）はどれも `preset`、版は `1` です。拡張子が違うので、`Presets`
フォルダへまとめて置いても、そのプラグインのものだけが一覧に出ます。

## かたち

```json
{
  "format": "preset",
  "version": 1,
  "values": {
    "meta": {
      "presetName": "My Sound",
      "presetAuthor": "",
      "presetVersion": "1.0.0",
      "presetComment": "",
      "presetGenre": "",
      "activeModeName": "OPNA",
      "pluginVersion": "3.0.0",
      "adpcmPath": "",
      "rhythmPath0": ""
    },
    "params": {
      "MODE": "0",
      "OPNA_ALG": "4"
    }
  }
}
```

## meta

見出しと、音声ファイルの場所が入ります。

| 鍵 | 内容 |
| --- | --- |
| `presetName` / `presetAuthor` / `presetVersion` | 名前・作者・版 |
| `presetComment` / `presetGenre` | コメントとジャンル |
| `activeModeName` | 保存したときのチャンネル名 |
| `pluginVersion` | 保存したプラグインの版 |
| `adpcmPath` | ADPCM の音声ファイル |
| `rhythmPath0` 〜 `rhythmPath7` | リズムのパッドごとの音声ファイル |
| `opzx7PcmPath0` 〜 / `opzx7WtPath0` 〜 / `opzx7Wt2Path0` 〜 | OPZX7 のオペレータごとの波形 |
| `wtPlusWavePath0` 〜 | WT+ の枠ごとの波形 |

**場所は `Samples` フォルダ（波形は `Wavetable` フォルダ）からの相対で
書かれます。** 絶対パスで書かれていればそのまま使うので、配布された
プリセットでも、素材をその下へ置けばそのまま鳴ります。

3.6.3 からは、相対パスの基準を **プリセットのファイルがあるフォルダ** にも
できます。チャンネルの UTILITY の **REL.PATH** で「ファイルのディレクトリ」を
選びます。プリセットと素材を 1 つのフォルダにまとめて配るときに使います。
読むときは、選んでいない側の基準も試すので、どちらの設定で書いたものも読めます。

## params

**オートメーションの名前をそのまま鍵にして**、値を文字で持ちます。
名前・型・範囲は [オートメーション一覧](/2686V-v4-Manual/reference/automation/) に
あります。

**書かれていないパラメータは、いまの値のまま残ります。** 使うチャンネルの
ぶんだけを書いたプリセットも作れます。持っていないチャンネルの名前が
書かれていても読み飛ばされるので、2686V で作ったプリセットを 26V で
読むこともできます。

## ラベル

[ラベル](/2686V-v4-Manual/guide/screen/#ラベル--見分けるための名前)（4.5.0 から）はオートメーションの対象ではないので、`params` ではなく `nodes` の並びに、
`type` が `NAME_LABEL` のものとして入ります。

```json
"nodes": [
  {
    "type": "NAME_LABEL",
    "attributes": {
      "OPNA_OP0": "Lead",
      "RHYTHM_PAD0": "Kick"
    }
  }
]
```

| 鍵 | 付いているもの |
| --- | --- |
| `OPNA_OP0` など | オペレーター（番号は 0 から） |
| `RHYTHM_PAD0` 〜 | RHYTHM のパッド |
| `WTPLUS_SLOT0` 〜 | WT+ のスロット |
| `ADPCMP_SLOT0` 〜 | ADPCM+ のスロット |
| `…_WAVE0` 〜 | WT PITCH MOD・WT AMP MOD の波形 |
| `WT_WT_CUSTOM_LABEL`・`WT2_WT_CUSTOM_LABEL` | 波形メモリ |
| `FX_EFFECT_LABEL`・`FX_FX_ORDER_LABEL` | エフェクト・FX の順番 |
| `OPNA_CATEGORY_AMP_ENV_LABEL` など | チャンネルの区分（[鍵の名前](/2686V-v4-Manual/reference/file-spec/#区分のラベル)） |
| `OPNA_OP0_CATEGORY_AMP_ENV_LABEL` など | オペレーター・パッドの区分 |

下の 4 つには、末尾の `_LABEL` を `_FILENAME` に替えた鍵で、ファイルの名前も入ります。

最初の名前のままのものは書かれません。

[チャンネルのラベル](/2686V-v4-Manual/guide/screen/#チャンネルのラベル)は、`type` が `CHANNEL_LABEL` のものに分けて入ります。鍵はチャンネルの名前です。

```json
{
  "type": "CHANNEL_LABEL",
  "attributes": {
    "OPNA": "Brass",
    "RHYTHM": "Live Kit"
  }
}
```

:::note[3.0.0 より前のプリセット]
以前は XML でした。読み込みだけは残してあるので、作り溜めたものはそのまま
使えます。書き出しは新しい形だけです。
[旧形式からの変換](/2686V-v4-Manual/files/convert/) を参照してください。
:::

置き場所は [ファイルの形式と置き場所](/2686V-v4-Manual/files/format/) を参照してください。
