---
title: PSG/SSG の波形
description: .ssgOptional.json / .ssgDuty.json / .ssgTri.json / .ssgNoise.json の中身
sidebar:
  order: 23
---

OPZX7・OP24 のオペレータで [PSG/SSG の波形](/2686V-v4-Manual/chips/opzx7/#psgssg-の波形)を選んだときの、
区分ごとのファイルです（4.5.0 から）。区分の見出しの右クリックから読み書きします。版（version）は
どれも `1` です。

| 拡張子 | 表記（format） | 区分 |
| --- | --- | --- |
| `.toneNoise.json` | `toneNoise` | FORM（[トーンとノイズ](/2686V-v4-Manual/reference/file-spec/tonenoise/) と同じファイル） |
| `.ssgOptional.json` | `ssgOptional` | OPTIONAL |
| `.ssgDuty.json` | `ssgDuty` | DUTY |
| `.ssgTri.json` | `ssgTri` | TRIANGLE / SAW |
| `.ssgNoise.json` | `ssgNoise` | NOISE |

DUTY RATIO ENVELOPE と PEAK RATIO ENVELOPE は、SSG チャンネルと同じ `.dutyEnv.json` /
`.peakEnv.json` です。

## かたち

```json
{
  "format": "ssgDuty",
  "version": 1,
  "values": {
    "dutyMode": 0,
    "dutyPreset": 0,
    "dutyVar": 0.5
  }
}
```

読む側は根の `format` を見て、合わないファイルは開きません。**書かれていない項目はそのままの値が
残ります**（初期値へは戻りません）。

## OPTIONAL の中身

| 鍵 | 型 | 内容 |
| --- | --- | --- |
| `speed` | 小数 | 再生の速さ |
| `holdEnable`・`holdCount`・`holdTarget`・`holdMin`・`holdMax` | — | [HOLD](/2686V-v4-Manual/chips/common/#hold--何周かしたら止める) |
| `keepEnable`・`waveStart`・`keepStart`・`waveEnd`・`keepEnd` | — | [KEEP](/2686V-v4-Manual/chips/common/#keep--1-周の一部だけを鳴らす) |

## DUTY の中身

| 鍵 | 型 | 範囲 | 初期値 |
| --- | --- | --- | ---: |
| `dutyMode` | 整数 | 0 〜 1（選択肢の番号） | 0 |
| `dutyPreset` | 整数 | 0 〜 8（選択肢の番号） | 0 |
| `dutyVar` | 小数 | 0 〜 0.5 | 0.5 |
| `dutyInvert` | 真偽 | false / true | false |
| `dutyFc` | 真偽 | false / true | false |
| `dutyFcFluc` | 小数 | 0 〜 1 | 0.2 |
| `dutyMoreFc` | 真偽 | false / true | false |
| `dutyMoreNes` | 真偽 | false / true | false |
| `dutyMoreSsg` | 真偽 | false / true | false |

## TRIANGLE / SAW の中身

| 鍵 | 型 | 範囲 | 初期値 |
| --- | --- | --- | ---: |
| `triKeyTrack` | 真偽 | false / true | true |
| `triFreq` | 小数 | 0 〜 8000 | 440 |
| `triPeak` | 小数 | 0 〜 1 | 0.5 |
| `triMoreFc` | 真偽 | false / true | false |

## NOISE の中身

| 鍵 | 型 | 範囲 | 初期値 |
| --- | --- | --- | ---: |
| `noiseMoreFc` | 真偽 | false / true | false |

オペレータ・チャンネルのファイルでは、これらを `ssg` という入れ子にまとめて持ちます。

置き場所は [ファイルの形式と置き場所](/2686V-v4-Manual/files/format/) を参照してください。
