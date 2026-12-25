---
title: ADPCMチャンネル
description: 音声ファイル 1 つをサンプラーのように鳴らすチャンネル
sidebar:
  order: 12
---

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_adpcm.png" alt="ADPCMチャンネル" style="width:600px;" />
	<figcaption>ADPCMチャンネル</figcaption>
</figure>

ADPCM は、**音声ファイルを 1 つ読み込んで、サンプラーのように鳴らす**
チャンネルです。YM2608B が持っていた ADPCM 再生にあたります。

RHYTHM が複数のパッドに短い音を並べるのに対し、こちらは**1 つの音を鍵盤で
音階として弾きます。** 声や環境音を持ち込んで、当時の音源らしく粗くする、
といった使い方に向きます。

:::note[86V では PCM]
86V では、 86 の仕様に合わせて、このチャンネルの名前が **PCM** になり、音質の初期値が **4bit PCM**
となっています。中身と操作は同じです。
:::

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_adpcm_86.png" alt="86VのPCMチャンネル" style="width:600px;" />
	<figcaption>86VのPCMチャンネル</figcaption>
</figure>

## 表記について

| 表記 | 意味 |
| --- | --- |
| **実機** | 実機にある機能。実機の仕様どおりに動きます |
| **独自** | 実機に無い、このプラグイン独自の拡張 |

## 画面の区分

### FORM — 音声ファイルの設定

**Load** でファイルを読み込みます。読み込んだ波形は画面で確認できます。

**LP.START / LP.END を波形の途中に置く**と、押している間そこだけを繰り返します。
持続する音を短い素材から作れます。

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **LOOP** | ファイル全体を繰り返す | [`ADPCM_LOOP`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-loop) |
| **P.OFFSET** | 頭出し（ミリ秒） | [`ADPCM_PCM_OFFSET`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pcm-offset) |
| **P.RATIO** | 再生の速さ | [`ADPCM_PCM_RATIO`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pcm-ratio) |
| **音色モード** | 切り出した範囲を 1 周期の音色とみなして鳴らす（下の説明） | [`ADPCM_PCM_TONE`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pcm-tone) |
| **端折り方** | 音色モードで、長い素材を 1 周期へ収めるやり方。7 種 | [`ADPCM_PCM_TONE_FIT`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pcm-tone-fit) |
| **1秒モード** | 切り出した範囲を 1 秒の音にまとめてから鳴らす（下の説明） | [`ADPCM_PCM_ONE_SEC`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pcm-one-sec) |
| **長いとき** | 範囲が 1 秒より長いときのまとめ方。間引き / スライス | [`ADPCM_PCM_ONE_SEC_LONG`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pcm-one-sec-long) |
| **短いとき** | 範囲が 1 秒より短いときのまとめ方。拡張 / 繰り返し / 無音 | [`ADPCM_PCM_ONE_SEC_SHORT`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pcm-one-sec-short) |
| **Loop Point Enable** | 繰り返す範囲を指定する | [`ADPCM_LOOPPOINT_EN`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-looppoint-en) |
| **LP.START / LP.END** | その範囲。全体を 0.0〜1.0 とした位置 | [`ADPCM_LOOPPOINT_ST`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-looppoint-st) |

#### 音色モード

**音色モード**を入れると、P.OFFSET / P.RATIO で切り出した範囲を **1 つの音色**（1 周期）とみなし、
押したキーの高さで繰り返します（**独自**・4.5.0 から）。440Hz のキーなら 1 秒に 440 回です。初期値は
切です。

1 周期に入りきらない長い素材は、**端折り方**で収め方を選びます。

| 端折り方 | 内容 | 向いている素材 |
| --- | --- | --- |
| **間引き**（初期値） | 範囲全体を 1 周期へ縮める | 短い波形 |
| **スライス** | 素材の速さのまま、頭から 1 周期に入るだけを使う | 頭の質感を使いたいもの |
| **圧縮(平均値)** | 縮めるときに平均をとる。丸い音になる | 雑音の多いもの |
| **圧縮(中央値)** | 縮めるときに中央の値をとる。平均より芯が残る | とがった雑音のあるもの |
| **ピーク** | 縮めるときに、いちばん大きい値をとる。明るくざらつく | アタックの強いもの |
| **周期平均** | 素材の中の周期を見つけ、重ねて平均する | 声・弦などの伸びる音 |
| **倍音抽出** | 倍音の強さを調べ、正弦波を足して作り直す。折り返しの雑音が出ない | 音程のある音 |

- 周期平均は、周期が見つからない素材（ドラムなど）では圧縮(平均値)と同じになります
- 圧縮(平均値) から下の 5 つは、鳴らす波形を前もって作っておきます。鳴っているあいだに P.OFFSET などを
  動かしても、効くのは次に押した音からです
- 次のときは鍵を押したときに波形を作るので、**音が途切れることがあります**。素材が長いほど
  起きやすくなります
  - 素材や設定を変えた直後
  - PARAM ENV やオートメーションなどで、P.OFFSET・P.RATIO を動かしているとき
- 音色モードのあいだは、ループの設定（**LOOP** を含む）と**1秒モード**は使えません

#### 1秒モード

**1秒モード**を入れると、P.OFFSET / P.RATIO で切り出した範囲を、長さ 1 秒の音にまとめてから鳴らします（**独自**）。長さの違う素材を、同じ長さの音としてそろえられます。初期値は切です。

鳴らす速さはいつもどおりキーで決まります。C3 で 1 秒ちょうど鳴り、高いキーほど短く、低いキーほど長くなります。

範囲が 1 秒より長いときは **長いとき**、短いときは **短いとき** でまとめ方を選びます。

| まとめ方 | 内容 |
| --- | --- |
| **間引き**（長いとき・初期値） | 間を置いて拾い、範囲全体を 1 秒へ縮める |
| **スライス**（長いとき） | 頭から 1 秒だけを使う |
| **拡張**（短いとき・初期値） | 範囲全体を 1 秒へ引き伸ばす |
| **繰り返し**（短いとき） | 範囲の終わりまで来たら頭へ戻る |
| **無音**（短いとき） | 範囲の終わりから 1 秒までは鳴らさない |

1秒モードのあいだは **Loop Point Enable**・**LP.START / LP.END**・**CNT** は使えません（薄く表示されます）。**LOOP** は使え、入れるとまとめた 1 秒の音を繰り返します。**音色モード**を入れているあいだは、1秒モードとまとめ方は使えません（音色モードが優先します）。

### OPTIONAL

読み込んだ音へ、ざらつきを混ぜられます（**独自**）。

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **T.LEVEL** | 読み込んだ音の側の量 | [`ADPCM_TONE`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-tone) |
| **N.LEVEL** | ざらつきの側の量 | [`ADPCM_NOISE`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-noise) |
| **N.FREQ** | ざらつきの高さ | [`ADPCM_NOISEFREQ`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-noisefreq) |
| **TONE: Use VALUE** | 鍵盤の音へ T.VALUE から決まる倍率を掛ける | [`ADPCM_TONE_VALUE_ON`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-tone-value-on) |
| **T.VALUE** | 実機のトーンの設定値 To（0〜4095）。倍率は 47 ÷ To（初期値 47 で 1 倍） | [`ADPCM_TONE_VALUE`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-tone-value) |
| **NOISE: Use VALUE** | N.FREQ の代わりに N.VALUE でざらつきの高さを決める | [`ADPCM_NOISE_VALUE_ON`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-noise-value-on) |
| **N.VALUE** | 実機のノイズの設定値 Tn（0〜31）。667000 ÷ (32 × Tn) Hz | [`ADPCM_NOISE_VALUE`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-noise-value) |
| **MIX** | 2 つの混ぜ具合 | [`ADPCM_NOISEMIX`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-noisemix) |

### PAN

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **PAN** | 定位。0 が左、0.5 が中央、1 が右 | [`ADPCM_PAN`](/2686V-v4-Manual/reference/automation/adpcm/#adpcm-pan) |

### FIX — 音程の固定

鍵盤の音程を無視して、決まった高さで鳴らします。打楽器のように、どの鍵を
押しても同じ高さで鳴ってほしいときに使います。

つまみは [FIX](/2686V-v4-Manual/chips/common/#fix) を参照してください。

## 共通の区分

以下は音源に依らない部分です。それぞれの詳しい説明は
[共通の区分](/2686V-v4-Manual/chips/common/) にまとめてあります。

| 区分 | 内容 |
| --- | --- |
| [**QUALITY(PCM)**](/2686V-v4-Manual/chips/common/#qualitypcm) | ビット数・記録方式・サンプリング周波数と、読み戻すときの補間 |
| [**ENVELOPE**](/2686V-v4-Manual/chips/common/#envelope) | [AMP ENV](/2686V-v4-Manual/chips/common/#amp-env) / [SSG HW AMP ENV](/2686V-v4-Manual/chips/common/#ssg-hw-amp-env) / [SSG SW AMP ENV\[256\]](/2686V-v4-Manual/chips/common/#ssg-sw-amp-env256) / [PITCH ENV](/2686V-v4-Manual/chips/common/#pitch-env) / [SSG HW PITCH ENV](/2686V-v4-Manual/chips/common/#ssg-hw-pitch-env) / [SSG SW PITCH ENV\[256\]](/2686V-v4-Manual/chips/common/#ssg-sw-pitch-env256) |
| [**WT PITCH MOD**](/2686V-v4-Manual/chips/common/#wt-pitch-mod) | 波形メモリによる音程の変調 |
| [**WT AMP MOD**](/2686V-v4-Manual/chips/common/#wt-amp-mod) | 波形メモリによる音量の変調 |
| [**LFO**](/2686V-v4-Manual/chips/common/#lfo) | 音量・音程を周期的に揺らす |
| [**MUL/DET**](/2686V-v4-Manual/chips/common/#muldet) | 音程をずらす |
| [**UNISON/HARMONY**](/2686V-v4-Manual/chips/common/#unisonharmony) | 同じ音を重ねて厚くする |
| [**UTILITY**](/2686V-v4-Manual/chips/common/#utility) | パラメータの読み書き |

## 付属のプリセット

`M-M-Pro` に、音声合成をリズム音源と ADPCM で組んだ例が入っています。

扱いは [ライセンス](/2686V-v4-Manual/reference/license/) を参照してください。

## オートメーション

ADPCM が DAW へ出すパラメータの一覧は
[ADPCM のオートメーション](/2686V-v4-Manual/reference/automation/adpcm/) に
あります。ID・型・範囲・初期値が並びます。
