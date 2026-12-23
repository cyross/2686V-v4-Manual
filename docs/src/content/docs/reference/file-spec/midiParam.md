---
title: MIDI の設定
description: .midiParam.json の中身
sidebar:
  order: 21
---

MIDI 区分の設定です（4.5.0 から）。

| | |
| --- | --- |
| **拡張子** | `.midiParam.json` / `.midiParam.yaml` |
| **表記（format）** | `midi` |
| **版（version）** | `1` |
| **書き出し・読み込み** | MIDI 区分の「エクスポート」/「インポート」 |

標準設定の `midi_std.params.json` も中身は同じです。こちらはいつも JSON で書きます。

## かたち

```json
{
  "format": "midi",
  "version": 1,
  "values": {
    "monoMode": true,
    "useVelocity": true,
    "fixedVelocity": 1.0,
    "pitchResetOnLegato": true
  }
}
```

読む側は根の `format` を見て、合わないファイルは開きません。**書かれていない項目はそのままの値が
残ります**（初期値へは戻りません）。

## 中身

| 鍵 | つまみ | 型 | 範囲 | 初期値 |
| --- | --- | --- | --- | ---: |
| `monoMode` | MonoPhonic | 真偽 | false / true | true（OP24V は false） |
| `useVelocity` | Use Velocity | 真偽 | false / true | true |
| `fixedVelocity` | Fixed Velocity | 小数 | 0 〜 1 | 1 |
| `pitchResetOnLegato` | PitchEnv Reset On Legato | 真偽 | false / true | true |

設定の使われ方は [MIDI](/2686V-v4-Manual/chips/common/#midi) を参照してください。

置き場所は [ファイルの形式と置き場所](/2686V-v4-Manual/files/format/) を参照してください。
