---
title: アルゴリズムマトリックス
description: .algmatrix.json の中身
sidebar:
  order: 22
---

OPZX7・OP24 のオペレータのつながりと、フィードバックの量です（4.5.0 から）。

| | |
| --- | --- |
| **拡張子** | `.algmatrix.json` / `.algmatrix.yaml` |
| **表記（format）** | `algMatrix` |
| **版（version）** | `1` |
| **書き出し・読み込み** | UTILITY の [EX]ALG/FB / [IM]ALG/FB、ALGORITHM/FEEDBACK の見出しの右クリック |

## かたち

```json
{
  "format": "algMatrix",
  "version": 1,
  "values": {
    "numOps": 8,
    "algMatrix": {
      "ops": [
        {
          "isCarrier": true,
          "mod": [0, 1, 0, 0, 0, 0, 0, 0],
          "fbMod": [1, 0, 0, 0, 0, 0, 0, 0]
        }
      ]
    },
    "feedback1": 0.0,
    "feedback2": 0.0
  }
}
```

読む側は根の `format` を見て、合わないファイルは開きません。ほかのファイルと違い、**書かれていない
つながりは外れます。** いまのつながりに足すのではなく、置き換えます。

## 中身

| 鍵 | 型 | 内容 |
| --- | --- | --- |
| `numOps` | 整数 | オペレータの数。OPZX7 は 8、OP24 は 24 |
| `algMatrix.ops` | 並び | オペレータ 1 つずつ。OP1 から順に `numOps` 個 |
| `feedback1`〜 | 小数 | そのオペレータの FB の量（-8.0〜8.0） |

`ops` の 1 つずつは次のとおりです。

| 鍵 | 型 | 内容 |
| --- | --- | --- |
| `isCarrier` | 真偽 | 出力（OUT）へ出すか |
| `mod` | 0 / 1 の並び | ROUTING のマス目 1 行ぶん |
| `fbMod` | 0 / 1 の並び | FEEDBACK のマス目 1 行ぶん |

## OPZX7 と OP24 のあいだで

同じ形なので、互いに読めます。

- OP24 で書いたものを OPZX7 で読むと、OP9 から先は読み飛ばします
- OPZX7 で書いたものを OP24 で読むと、OP9 から先はつながりを外し、FB を初期値へ戻します
- OPZX7 は、読むとモードをアルゴリズムマトリックスへ切り替えます

置き場所は [ファイルの形式と置き場所](/2686V-v4-Manual/files/format/) を参照してください。
