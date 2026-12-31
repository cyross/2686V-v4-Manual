---
title: OPZX7 チャンネル
description: .param.opzx7s.json の中身
sidebar:
  order: 35
---

チャンネル 1 つぶんの設定をまとめたファイルです。

| | |
| --- | --- |
| **拡張子** | `.param.opzx7s.json` / `.param.opzx7s.yaml` |
| **表記（format）** | `opzx7` |
| **版（version）** | `1` |
| **書き出し・読み込み** | UTILITY の [EX] / [IM]。FM 音源のタブの [EX]OPZX7S Params も同じ形で書き出します |
| **音源の説明** | [opzx7](/2686V-v4-Manual/chips/opzx7/) |

OP24V の [OP24 チャンネル](/2686V-v4-Manual/chips/op24/)も同じかたちです（4.5.0 から）。拡張子は
`.param.op24.json` / `.param.op24.yaml`、表記は `op24` で、`ops` は 24 個並びます。決まったアルゴリズムと
ALG ENV の項目はありません。

## かたち

```json
{
  "format": "opzx7",
  "version": 1,
  "values": { ... }
}
```

読む側は根の `format` を見て、合わないファイルは開きません。**書かれていない
項目はそのままの値が残ります**（初期値へは戻りません）。

## チャンネルのつまみ

| 鍵 | 型 | 範囲 | 初期値 |
| --- | --- | --- | ---: |
| `CHANNEL_LABEL` | 文字 | [チャンネルのラベル](/2686V-v4-Manual/guide/screen/#チャンネルのラベル)。64 文字まで（4.5.0 から） | （なし） |
| `algMode` | int | — | — |
| `alg` | 整数 | 1 〜 130（選択肢の番号 + 1） | 16 |
| `feedback1` | 小数 | -8 〜 8 | 0 |
| `feedback2` | 小数 | -8 〜 8 | 0 |
| `feedback3` | 小数 | -8 〜 8 | 0 |
| `feedback4` | 小数 | -8 〜 8 | 0 |
| `feedback5` | 小数 | -8 〜 8 | 0 |
| `feedback6` | 小数 | -8 〜 8 | 0 |
| `feedback7` | 小数 | -8 〜 8 | 0 |
| `feedback8` | 小数 | -8 〜 8 | 0 |
| `panpotEnable` | 真偽 | false / true | false |
| `panpot` | 整数 | 0 〜 31 | 15 |
| `opStereo`（4.5.0 から） | 真偽 | false / true | false |

## チャンネルの中の入れ子

| 鍵 | 中身 |
| --- | --- |
| `level` | チャンネルの音量と再生遅延。`level` と `delay` を持ちます |
| `algMatrixComp` | アルゴリズムマトリックス。`ops` の並びに、`isCarrier` と `mod` / `fbMod` の並びを持ちます |
| `ssgHwEnv` | [ssgHwEnv](/2686V-v4-Manual/reference/file-spec/ssghwenv/) と同じ |
| `ssgSwEnv256` | [ssgSwEnv256](/2686V-v4-Manual/reference/file-spec/ssgswenv256/) と同じ |
| `glLfo` | [glLfo](/2686V-v4-Manual/reference/file-spec/lfoopzx7/) と同じ |
| `quality` | [quality](/2686V-v4-Manual/reference/file-spec/quality/) と同じ |
| `unison` | [unison](/2686V-v4-Manual/reference/file-spec/unison/) と同じ |
| `ampEnv` | [ampEnv](/2686V-v4-Manual/reference/file-spec/ampenv/) と同じ |
| `ssgSwPEnv256` | [ssgSwPEnv256](/2686V-v4-Manual/reference/file-spec/ssgswpenv256/) と同じ |
| `wtMod` | [wtMod](/2686V-v4-Manual/reference/file-spec/wtmod/) と同じ |

## `ops` の並び

オペレータ 8 つぶんが並びます。それぞれ次を持ちます。

| 鍵 | 型 | 範囲 | 初期値 |
| --- | --- | --- | ---: |
| `NAME_LABEL` | 文字 | [ラベル](/2686V-v4-Manual/guide/screen/#ラベル--見分けるための名前)。64 文字まで（4.5.0 から） | （なし） |
| `rgEn` | 真偽 | false / true | true |
| `rgAr` | 整数 | 0 〜 31 | 31 |
| `rgD1r` | 整数 | 0 〜 31 | 31 |
| `rgD1l` | 整数 | 0 〜 15 | 0 |
| `rgD2r` | 整数 | 0 〜 31 | 0 |
| `rgRr` | 整数 | 0 〜 31 | 31 |
| `rgTl` | 整数 | 0 〜 63 | 0 |
| `ar` | 小数 | 0.001 〜 10 | 0.001 |
| `d1r` | 小数 | 0.001 〜 10 | 0.001 |
| `d1l` | 小数 | 0 〜 1 | 1 |
| `d2r` | 小数 | 0.001 〜 10 | 0.001 |
| `rr` | 小数 | 0.001 〜 10 | 0.001 |
| `tl` | 小数 | 0 〜 1 | 1 |
| `ksEn` | 真偽 | false / true | false |
| `ksMode` | 整数 | 1 〜 3（選択肢の番号 + 1） | 1 |
| `ksrMA7` | 真偽 | false / true | false |
| `kslMA7` | 整数 | 1 〜 4（選択肢の番号 + 1） | 1 |
| `ksrOPZ` | 整数 | 0 〜 3 | 0 |
| `kslOPZ` | 整数 | 0 〜 99 | 0 |
| `ksBp` | 整数 | 0 〜 127 | 60 |
| `ksLc` | 整数 | 1 〜 4（選択肢の番号 + 1） | 1 |
| `ksRc` | 整数 | 1 〜 4（選択肢の番号 + 1） | 1 |
| `ksLd` | 小数 | 0 〜 1 | 0 |
| `ksRd` | 小数 | 0 〜 1 | 0 |
| `ksRs` | 整数 | 0 〜 7 | 0 |
| `bypass` | 真偽 | false / true | false |
| `sus` | 真偽 | false / true | false |
| `xof` | 真偽 | false / true | false |
| `kor` | 真偽 | false / true | false |
| `mask` | 真偽 | false / true | false |
| `stereoPan`（4.5.0 から） | 小数 | -10 〜 10（メートル） | 0 |
| `stereoDepth`（4.5.0 から） | 小数 | -10 〜 10（メートル） | 0 |
| `stereoUseWidth`（4.5.0 から） | 真偽 | false / true | false |
| `stereoWidth`（4.5.0 から） | 小数 | 0 〜 10（メートル） | 0 |
| `ws` | 整数 | 1 〜 74（選択肢の番号 + 1） | 1 |
| `pcmFile` | ? | — | — |
| `wtFile` | ? | — | — |
| `wt2File` | ? | — | — |
| `pcmOffset` | 小数 | 0 〜 2000 | 0 |
| `pcmRatio` | 小数 | 0.05 〜 1 | 1 |
| `pcmFixedSpeed` | 真偽 | false / true | false |
| `pcmTone` | 真偽 | false / true | false |
| `pcmToneFit` | 整数 | 0 〜 6（選択肢の番号） | 0 |
| `pcmOneSec` | 真偽 | false / true | false |
| `pcmOneSecLong` | 整数 | 0 〜 1（選択肢の番号） | 0 |
| `pcmOneSecShort` | 整数 | 0 〜 2（選択肢の番号） | 0 |
| `loopPointEnable` | 真偽 | false / true | false |
| `loopPointStart` | 小数 | 0 〜 0.999999 | 0 |
| `loopPointEnd` | 小数 | 1e-06 〜 1 | 1 |
| `se` | 整数 | 1 〜 16（選択肢の番号 + 1） | 1 |
| `seFreq` | 小数 | 0.1 〜 30 | 1 |

さらに、次の入れ子を持ちます。

| 鍵 | 中身 |
| --- | --- |
| `ssg` | [PSG/SSG の波形](/2686V-v4-Manual/reference/file-spec/ssgwave/)の区分をまとめたもの（4.5.0 から） |
| `mulDetune` | [mulDetune](/2686V-v4-Manual/reference/file-spec/detune/) と同じ |
| `fix` | 音程の固定。`enable` と `freq` を持ちます |
| `lfo` | [lfo](/2686V-v4-Manual/reference/file-spec/lfoopzx7/) と同じ |
| `pitchEnv` | [pitchEnv](/2686V-v4-Manual/reference/file-spec/pitchenv/) と同じ |
| `ssgSwEnv` | 3.6.3 までの 6 段の SSG SW AMP ENV。4.0.0 では書き出さない。読み込むと `ssgSwEnv256` へ写す（[ssgSwEnv](/2686V-v4-Manual/reference/file-spec/ssgswenv/)） |
| `ssgSwEnv256` | [ssgSwEnv256](/2686V-v4-Manual/reference/file-spec/ssgswenv256/) と同じ |
| `ssgSwPEnv256` | [ssgSwPEnv256](/2686V-v4-Manual/reference/file-spec/ssgswpenv256/) と同じ |

:::note
`ops` の中の**ファイルの場所**（`filePath` / `pcmFile` /
`wtFile` / `wt2File`）は、`Samples` フォルダからの相対でも書けます。
絶対パスで書かれていればそのまま使います。
:::

置き場所は [ファイルの形式と置き場所](/2686V-v4-Manual/files/format/) を参照してください。
