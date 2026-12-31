---
title: OPZX7Sチャンネル
description: OPZ / OPX / MA-7 / OPS のいいところを集めた、独自の 8 オペレータ FM
sidebar:
  order: 6
---

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/channel/ch_opzx7s.png" alt="OPZX7Sチャンネル" style="width:600px;" />
	<figcaption>OPZX7Sチャンネル</figcaption>
</figure>

OPZX7S は、**実機には存在しない独自のチャンネル**です。OPZ・OPX・MA-7・OPS の FM 音源部分の
それぞれから良いところを取り、そこへ独自の拡張を足したものです。

このシリーズで**最も自由度が高い**チャンネルで、専用プラグインの
[OPZX7S](/2686V-v4-Manual/plugins/compare/) もこれ 1 つに絞ったものです。

:::note[実機の再現ではありません]
元になった音源には分かっていない部分も多く（とくに OPX）、**100% の再現は
できません。** 再現できるところは再現しつつ、足りないところは近い形で組んだ
実装です。
:::

## オペレータとアルゴリズム

| 項目 | 内容 |
| --- | --- |
| オペレータ数 | **最大 8** |
| アルゴリズム | OPX / OPZ / MA-7 / OPS のものを選択 ＋ 独自の 1OP〜8OP |
| フィードバック | **オペレータごとに独立**（実数、-8.0〜8.0） |

フィードバックが**オペレータごとに実数で**設定できるのは、元になったどの音源
にもない点です。負の値も入れられます。

詳細は、[リファレンス](../reference/lists-algorithm.md#opzx7s) をご参照ください。

### アルゴリズムマトリックス

<figure class="shot">
	<img src="/2686V-v4-Manual/ui/parts/alg_matrix_edit.png" alt="アルゴリズムマトリックスの編集ダイアログ" style="width:460px;" />
	<figcaption>編集ダイアログ。左がマトリックス、右が OP 図（何もつないでいない状態）</figcaption>
</figure>

決まったアルゴリズムから選ぶ代わりに、**変調とフィードバックの経路を
チェックボックスで自分で組めます。**

- 1OP から 8OP まで、どのオペレータがどこへ掛かるかを直接指定
- 従来の仕様ではあり得ない結線もできます

OP 図の下の「**編集**」を押すと、マス目のダイアログが開きます（4.5.0 から）。変えたところは
その場で音に反映します。**ESC** か、外側のクリックで閉じます。

ルーティング（変調と出力）とフィードバックのマス目は、上の **ROUTING /
FEEDBACK** のスイッチで切り替えて 1 つずつ出します（3.6.3 から）。どちらを
出しているかは保存しません。

マス目にマウスを乗せると、つなぐ元と先のオペレータが「1: Lead -> 2: Bass」のように吹き出しに
出ます（4.5.0 から）。名前は[ラベル](/2686V-v4-Manual/guide/screen/#ラベル--見分けるための名前)で、付けていなければ番号だけです。OUT の行では
「1: Lead -> OUT」になります。図のオペレータに乗せても、番号とラベルが出ます。

マス目の下のボタンで、チェックをまとめて入切できます（4.5.0 から）。

| ボタン | はたらき |
| --- | --- |
| **全てクリア** | ROUTING と FEEDBACK をすべて外す |
| **ROUTINGをクリア** | ROUTING（OUT を含む）をすべて外す |
| **FEEDBACKをクリア** | FEEDBACK をすべて外す |
| **キャリアーをクリア** | OUT をすべて外す |
| **モジュレーターをクリア** | OUT 以外の ROUTING をすべて外す |
| **自身にFB** | すべてのオペレータを、自分へ戻すフィードバックにする |
| **MODの先頭のみFB** | 変調の先頭のオペレータだけを、自分へ戻すフィードバックにする |

出力へ届かなくなったつながりは、自動で外れます。OUT をすべて外すと、変調とフィードバックも
外れます。

アルゴリズムの図は画面にリアルタイムで描かれるので、組んだ結線がそのまま
確認できます。図の高さは、つないだ段の数に合わせて変わります（4.5.0 から）。下端のつまみを
ドラッグすると好きな高さにでき、「**高さの自動調整**」かつまみのダブルクリックで元へ戻ります。

つながりと FB の量は、UTILITY の **[EX]ALG/FB** / **[IM]ALG/FB** で `.algmatrix.json` へ
書き出し・読み込みできます（4.5.0 から）。[OP24](/2686V-v4-Manual/chips/op24/) とも行き来できます。

## 画面の区分

### ALGORITHM / FEEDBACK

アルゴリズムの選択、マトリックス、オペレータごとのフィードバック。


| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **Mode** | 組み込みアルゴリズムを使うか、マトリックスで組むかを選ぶ（オートメーションには出ません） | — |
| **ALG** | 組み込みアルゴリズム。130 種 | [`OPZX7_ALG`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-alg) |
| **FB.TARGET** | 下の **FB** がどのオペレータを指すか（オートメーションには出ません） | — |
| **FB** | **オペレータごと**のフィードバック。負の値も指定できる（**独自**） | [`OPZX7_FB[1-8]`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-fb-1-8) |

### WAVE SHAPE

**このチャンネルの要です。** オペレータが出す波形を選びます。

| 種類 | 内容 |
| --- | --- |
| 内蔵波形 | MA-7 / OPZ の波形 ＋ 独自波形 |
| 音声ファイル | 読み込んだ音を波形として使う（OPX の再現） |
| 波形メモリ | `.wt` / `.wt2` ファイル（MA-7 の再現） |
| PSG/SSG | SSG チャンネルと同じ鳴り方の波形（**独自**・4.5.0 から） |

音声ファイルは**再生開始位置と再生割合**も決められます。読み込んだ波形は画面
で確認できます。


| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **WS** | オペレータの波形。74 種。31 番が PCM、15 番が `.wt`、23 番が `.wt2`、73 番が [PSG/SSG](#psgssg-の波形) | [`OPZX7_OP[0-7]_WS`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ws) |
| **P.OFFSET** | PCM の頭出し（ミリ秒） | [`OPZX7_OP[0-7]_PCM_OFFSET`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-offset) |
| **P.RATIO** | PCM の再生の速さ | [`OPZX7_OP[0-7]_PCM_RATIO`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-ratio) |
| **等速** | どのキーでも素材の速さのまま鳴らす（下の説明） | [`OPZX7_OP[0-7]_PCM_FIXED_SPEED`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-fixed-speed) |
| **音色モード** | 切り出した範囲を 1 周期の音色とみなして鳴らす（下の説明） | [`OPZX7_OP[0-7]_PCM_TONE`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-tone) |
| **端折り方** | 音色モードで、長い素材を 1 周期へ収めるやり方。7 種 | [`OPZX7_OP[0-7]_PCM_TONE_FIT`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-tone-fit) |
| **1秒モード** | 切り出した範囲を 1 秒の音にまとめてから鳴らす（下の説明） | [`OPZX7_OP[0-7]_PCM_ONE_SEC`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-one-sec) |
| **長いとき** | 範囲が 1 秒より長いときのまとめ方。間引き / スライス | [`OPZX7_OP[0-7]_PCM_ONE_SEC_LONG`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-one-sec-long) |
| **短いとき** | 範囲が 1 秒より短いときのまとめ方。拡張 / 繰り返し / 無音 | [`OPZX7_OP[0-7]_PCM_ONE_SEC_SHORT`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-pcm-one-sec-short) |
| **Loop Point Enable** | PCM の繰り返しを使う | [`OPZX7_OP[0-7]_LOOPPOINT_EN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-looppoint-en) |
| **LP.START / LP.END** | 繰り返す範囲。全体を 0.0〜1.0 とした位置 | [`OPZX7_OP[0-7]_LOOPPOINT_ST`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-looppoint-st) |

#### 等速

**等速**を入れると、どのキーを押しても素材の速さのまま鳴らします（**独自**・4.5.0 から）。キャリアでも
モジュレータでも効きます。**FIX** を入れているときは FIX が優先し、**音色モード**のあいだは使えません。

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
- 次のときは鍵を押したときに波形を作るので、**音が途切れることがあります**。素材が長いほど、
  また音色モードのオペレータが多いほど起きやすくなります
  - 素材や設定を変えた直後
  - PARAM ENV やオートメーションなどで、P.OFFSET・P.RATIO を動かしているとき
- 音色モードのあいだは、ループの設定と**等速**・**1秒モード**は使えません

#### 1秒モード

**1秒モード**を入れると、P.OFFSET / P.RATIO で切り出した範囲を、長さ 1 秒の音にまとめてから鳴らします（**独自**）。長さの違う素材を、同じ長さの音としてそろえられます。初期値は切です。

鳴らす速さはいつもどおりキーで決まります。C3 で 1 秒で 1 周し、高いキーほど速く回ります。**等速**を入れていれば、どのキーでも 1 秒で 1 周します。

範囲が 1 秒より長いときは **長いとき**、短いときは **短いとき** でまとめ方を選びます。

| まとめ方 | 内容 |
| --- | --- |
| **間引き**（長いとき・初期値） | 間を置いて拾い、範囲全体を 1 秒へ縮める |
| **スライス**（長いとき） | 頭から 1 秒だけを使う |
| **拡張**（短いとき・初期値） | 範囲全体を 1 秒へ引き伸ばす |
| **繰り返し**（短いとき） | 範囲の終わりまで来たら頭へ戻る |
| **無音**（短いとき） | 範囲の終わりから 1 秒までは鳴らさない |

1秒モードのあいだは **Loop Point Enable**・**LP.START / LP.END**・**CNT** は使えません（薄く表示されます）。**音色モード**を入れているあいだは、1秒モードとまとめ方は使えません（音色モードが優先します）。

#### PSG/SSG の波形

**WS** で「**73 ★★ PSG/SSG**」を選ぶと、そのオペレータを [SSG チャンネル](/2686V-v4-Manual/chips/ssg/)と
同じ波形（矩形波 / 三角波・ノコギリ波 + ノイズ）で鳴らします（**独自**・4.5.0 から）。FM の変調も
掛かります。

選んでいるあいだ、WAVE SHAPE の下に次の区分が並びます。どれもオペレータごとに持ちます。

| 区分 | 内容 |
| --- | --- |
| **FORM** | 波形の種類・トーンとノイズの量・ノイズの高さ・MIX |
| **OPTIONAL** | SPEED と、波形を止める HOLD |
| **DUTY** / **DUTY RATIO ENVELOPE** | デューティ比と、その動き（FORM が `0: Pulse` のとき） |
| **TRIANGLE / SAW** / **PEAK RATIO ENVELOPE** | 頂点の位置と、その動き（FORM が `1: Triangle / Saw` のとき） |
| **NOISE** | More Real FC |

つまみの意味は [SSG チャンネル](/2686V-v4-Manual/chips/ssg/) と同じです。区分の見出しの右クリックから、
区分ごとにコピー・貼り付け・読み込み・書き出しができます。FORM のファイル（`.toneNoise`）と
エンベロープのファイル（`.dutyEnv` / `.peakEnv`）は、SSG チャンネルと行き来できます。

### AMP ENV

オペレータごとの音量エンベロープです。**MA-7 準拠**で、切り替えると実数でも
設定できます。**KOR / XOF / Bypass / AL** の独自オプションが付きます。


#### Register Mode の切り替え

**Register Mode** で、実機と同じ段で決めるか、秒とレベルで直に決めるかを切り替えます。つまみの名前は MA-7 にならって、どちらも **AR / DR / SL / SR / RR / TL** です。

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **Register Mode** | オンでレジスタの段、オフで秒とレベルで決める | [`OPZX7_OP[0-7]_R_EN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-r-en) |

#### Register Mode = オン（レジスタの段）

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **AR** | アタックレート | [`OPZX7_OP[0-7]_R_AR`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-r-ar) |
| **DR** | ディケイレート | [`OPZX7_OP[0-7]_R_D1R`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-r-d1r) |
| **SL** | サステインレベル | [`OPZX7_OP[0-7]_R_D1L`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-r-d1l) |
| **SR** | サステインレート | [`OPZX7_OP[0-7]_R_D2R`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-r-d2r) |
| **RR** | リリースレート | [`OPZX7_OP[0-7]_R_RR`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-r-rr) |
| **TL** | トータルレベル。**大きいほど音が小さくなる** | [`OPZX7_OP[0-7]_R_TL`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-r-tl) |

#### Register Mode = オフ（秒とレベル）

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **AR** | 立ち上がりの時間（秒） | [`OPZX7_OP[0-7]_AR`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ar) |
| **DR** | 減衰の時間（秒） | [`OPZX7_OP[0-7]_D[1-2]R`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-d-1-2-r) |
| **SL** | 下がりきる高さ | [`OPZX7_OP[0-7]_D1L`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-d1l) |
| **SR** | 押しているあいだ減り続ける時間（秒） | [`OPZX7_OP[0-7]_D[1-2]R`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-d-1-2-r) |
| **RR** | 余韻の時間（秒） | [`OPZX7_OP[0-7]_RR`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-rr) |
| **TL** | 出力の大きさ。**大きいほど音が大きくなる** | [`OPZX7_OP[0-7]_TL`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-tl) |

#### どちらのモードでも使うもの

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **SUS** | キーオフのあとも音を保つ | [`OPZX7_OP[0-7]_SUS`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-sus) |
| **XOF** | RR を無視して減衰させない（**独自**） | [`OPZX7_OP[0-7]_XOF`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-xof) |
| **KOR** | 鍵を離しても、指定の時間まで減衰させない（**独自**） | [`OPZX7_OP[0-7]_KOR`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-kor) |
| **USE AL** / **AL** | アタックの登り着く先を AL にする（**独自**・4.5.0 から）。「SHOW AL」で出します | [`OPZX7_OP[0-7]_AL_EN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-al-en) / [`OPZX7_OP[0-7]_AL`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-al) |
| **Bypass** | このオペレータの音量エンベロープを通さない（**独自**） | [`OPZX7_OP[0-7]_AMP_BYPASS`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-amp-bypass) |

AL は 0.0〜1.0 で、そこから SL へ向かいます。レートの速さは変わらないので、AL が低いほど早く
登り終えます。

### MUL / DET

**MUL** は MA-7 準拠の選択に加えて、OPZ の MulRatio を拡張したものが使えます。
上限が大きく引き上げてあります。

**DT** は OPZ の DT / DT2 に、自由に値を決められる **DT3** を足してあります。


[MUL/DET](/2686V-v4-Manual/chips/common/#muldet) をオペレータごとに置いたものです。

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **MUL** | 逓倍。22 段 | [`OPZX7_OP[0-7]_MUL`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-mul) |
| **MUL.RATE** | 倍率を自由に決める（**独自**） | [`OPZX7_OP[0-7]_MUL_RATIO`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-mul-ratio) |
| **DT1 / DT2 / DT3** | デチューン。DT3 はセントで指定できる（**独自**） | [`OPZX7_OP[0-7]_DT`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-dt) |

### LFO

AM と PM で**周波数と同期を別々に**設定できます。掛かり具合の幅も広く取って
あります。**チャンネル単位とオペレータ単位の両方**で設定でき、独自波形も
選べます。

### SSG HW ENV

OPNA の SSG ハードウェアエンベロープをここでも使えます。独自波形と範囲指定
付きです。


オペレータごとに掛ける SSG のエンベロープです。チャンネル全体へ掛けるものは [SSG HW AMP ENV](/2686V-v4-Manual/chips/common/#ssg-hw-amp-env) にあります。

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **SSG.SHAPE** | 形。Normal（掛けない）＋ 8 種類 | [`OPZX7_OP[0-7]_SE`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-se) |
| **FREQ** | 繰り返しの速さ | [`OPZX7_OP[0-7]_SEFREQ`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-sefreq) |

### KEY SCALE

**MA-7 / OPZ / OPS** の設定をそれぞれ切り替えられます。


#### Mode の選択

オペレータごとに MODE を選びます。**MODE で出るつまみが変わります。**

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **Enable** | キースケールを使う | [`OPZX7_OP[0-7]_KS_EN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ks-en) |
| **MODE** | どのやり方で効かせるか。MA-7 / OPZ / OPS | [`OPZX7_OP[0-7]_KS_MODE`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ks-mode) |

#### MODE = MA-7

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **KSR** | 音が高いほどエンベロープを速める | [`OPZX7_OP[0-7]_KSR`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ksr) |
| **KSL** | 音が高いほど音量を下げる度合い。OFF / 1.5 / 3.0 / 6.0 dB/oct | [`OPZX7_OP[0-7]_KSL`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ksl) |

#### MODE = OPZ

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **KSR** | 音が高いほどエンベロープを速める | [`OPZX7_OP[0-7]_KSR_OPZ`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ksr-opz) |
| **KSL** | 音が高いほど音量を下げる度合い | [`OPZX7_OP[0-7]_KSL_OPZ`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ksl-opz) |

#### MODE = OPS

OPS のやり方だけ**折れ点を持ちます**。ある音の高さを境に、左右で別々の曲げ方を指定できます。

| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **BREAK.PT** | 折れ点にする音の高さ（ノート番号） | [`OPZX7_OP[0-7]_KS_BP`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ks-bp) |
| **L.CURVE / R.CURVE** | 折れ点の左右で、どう曲げるか | [`OPZX7_OP[0-7]_KS_LC`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ks-lc) |
| **L.DEPTH / R.DEPTH** | 折れ点の左右で、どれだけ下げるか | [`OPZX7_OP[0-7]_KS_LD`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ks-ld) |
| **RT.SCALE** | エンベロープの速さへの効き | [`OPZX7_OP[0-7]_KS_RS`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-ks-rs) |

### MASK / PANPOT / OPTIONAL

オペレータごとの音の止め、左右の定位、追加の動作です。


| つまみ | 内容 | オートメーション |
| --- | --- | --- |
| **MASK** | このオペレータを鳴らさない | [`OPZX7_OP[0-7]_MASK`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-mask) |
| **Enable** | 定位を使う | [`OPZX7_PANPOT_EN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-panpot-en) |
| **PANPOT** | 定位。0 が左、15 が中央、31 が右 | [`OPZX7_PANPOT`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-panpot) |
| **OP STEREO** | オペレータごとの位置（[PANNER](#panner)）を使う（**独自**・4.5.0 から） | [`OPZX7_STEREO_EN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-stereo-en) |

### PANNER

オペレータを、聴く人から見た左右と前後に置き、横幅を付けます（**独自**・4.5.0 から）。位置は**メートル**で決めます。
区分は、オペレータの設定の **OPTIONAL** の下にあります。PANPOT の **OP STEREO** を入れたときだけ効きます。
初期値は切で、切のあいだはこれまでと同じ音です。

| つまみ | 内容 | 範囲 | 初期値 | オートメーション |
| --- | --- | --- | --- | --- |
| **PAN** | 左右の位置。正の値が右、負の値が左 | -10 〜 10 m | 0 | [`OPZX7_OP[0-7]_ST_PAN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-st-pan) |
| **DEPTH** | 前後の位置。正の値が前、負の値が後ろ | -10 〜 10 m | 0 | [`OPZX7_OP[0-7]_ST_DEPTH`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-st-depth) |
| **USE WIDTH** | WIDTH を使う | ON / OFF | OFF | [`OPZX7_OP[0-7]_ST_WIDTH_EN`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-st-width-en) |
| **WIDTH** | 音源そのものの横幅 | 0 〜 10 m | 0 | [`OPZX7_OP[0-7]_ST_WIDTH`](/2686V-v4-Manual/reference/automation/opzx7/#opzx7-op-0-7-st-width) |

PAN と DEPTH がどちらも 0 で、USE WIDTH が切なら、聴く人と同じ位置で鳴っている音、つまり OP STEREO が
切のときと同じ音です。

#### 位置と音の変わり方

聴く人から離れるほど、音が小さく、こもった音になります。音量と左右は、PAN と DEPTH を合わせた
距離で決まります。

| 位置 | 音量 | 左右 |
| --- | --- | --- |
| 前か後ろへ 1 m | 約 -0.6 dB | 中央 |
| 前か後ろへ 5 m | 約 -7 dB | 中央 |
| 前か後ろへ 10 m | 約 -12 dB | 中央 |
| 右へ 1 m | 約 -0.6 dB | 少し右 |
| 右へ 5 m | 約 -7 dB | 大きく右 |
| 右へ 10 m | 約 -12 dB | ほぼ右端 |
| 右へ 5 m・前へ 10 m | 約 -13 dB | 右寄り |

- PAN だけを動かしても、離れたぶん音が小さくなります。音量を保ちたいときは TL で補ってください
- 同じ PAN でも、DEPTH で前後に離れるほど中央へ寄ります
- 前と後ろは音量が同じで、**後ろのほうがこもった音**になります

#### 音源の横幅（WIDTH）

**USE WIDTH** を入れると、オペレータの音を左右へ広げられます。同じ幅でも、遠くに置くほど狭く聞こえます。
表の割合は、広がりの最大を 100% としたときの目安です。

| WIDTH | PAN・DEPTH とも 0 | 前へ 10 m |
| --- | --- | --- |
| 2 m | 約 37% | 約 10% |
| 5 m | 約 71% | 約 24% |
| 10 m | 約 89% | 約 44% |

- 位相を約 90 度ずらした音を、左へ足して右から引いて広げます。左右をモノラルに足すと、ずらした音は
  打ち消し合うので、音が痩せません
- 広げるほど、左右それぞれの音は少し大きくなります（いちばん広げて約 2.5 dB）
- PAN を大きく振ると片側の音が小さくなるので、広がりは分かりにくくなります
- USE WIDTH を入れたオペレータは位相が変わるので、ほかのキャリアと重なったときの響きも少し変わります。
  WIDTH が 0 m のままでも同じです
- ヘッドホンでは、低い音が片側へ寄って感じられることがあります。気になるときは WIDTH を下げてください

#### 効く範囲

- 効くのは**キャリアが音を出すところだけ**です。変調とフィードバックは、これまでどおりモノラルのままです。
  キャリアとモジュレータを兼ねるオペレータでも、ほかのオペレータへの変調は変わりません
- つまみは、TARGET のオペレータがキャリアのときだけ動かせます（WIDTH は、さらに USE WIDTH を入れたときだけ）。**ALG ENV** を使っているあいだは、
  いまの ALG でキャリアでないオペレータも動かせます
- チャンネル全体の **PANPOT** とユニゾンの広がりは、このあとに掛かります
- 残響は付かないので、奥行きをさらに出すときは FX の [REVERB](/2686V-v4-Manual/fx/reverb/) と組み合わせてください
- [PARAM ENV](/2686V-v4-Manual/chips/common/#param-env256) と
  [TAP PARAM SEQUENCER](/2686V-v4-Manual/chips/common/#tap-param-sequencer) の TARGET で **STEREO PAN** /
  **STEREO DEPTH** / **STEREO WIDTH** を選ぶと、鳴っているあいだに動かせます

:::tip[離したあとの位置]
PARAM ENV の LR（離したあとに向かう値）は、はじめは 0 m です。離したあとも位置を
保ちたいときは、LR も同じ値にしてください。
:::

## オペレータごとのエンベロープ

このチャンネルは、オペレータ 1 つずつに次のエンベロープを持てます。

- SSG ソフトウェア音量エンベロープ（6 タップ / 11 タップ）
- ピッチエンベロープ（3 タップ / 11 タップ）

チップ全体に掛かるエンベロープとは別に動くので、**オペレータごとに違う動きを
させたうえで、全体をもう一度動かす**という重ね方ができます。

## 共通の区分

以下は音源に依らない部分です。それぞれの詳しい説明は
[共通の区分](/2686V-v4-Manual/chips/common/) にまとめてあります。

| 区分 | 内容 |
| --- | --- |
| [**QUALITY**](/2686V-v4-Manual/chips/common/#quality) | ビット数とサンプリング周波数を落として質感を作る |
| [**ENVELOPE**](/2686V-v4-Manual/chips/common/#envelope) | [AMP ENV](/2686V-v4-Manual/chips/common/#amp-env) / [SSG HW AMP ENV](/2686V-v4-Manual/chips/common/#ssg-hw-amp-env) / [SSG SW AMP ENV\[256\]](/2686V-v4-Manual/chips/common/#ssg-sw-amp-env256) / [PITCH ENV](/2686V-v4-Manual/chips/common/#pitch-env) / [SSG HW PITCH ENV](/2686V-v4-Manual/chips/common/#ssg-hw-pitch-env) / [SSG SW PITCH ENV\[256\]](/2686V-v4-Manual/chips/common/#ssg-sw-pitch-env256) |
| [**WT PITCH MOD**](/2686V-v4-Manual/chips/common/#wt-pitch-mod) | 波形メモリによる音程の変調 |
| [**WT AMP MOD**](/2686V-v4-Manual/chips/common/#wt-amp-mod) | 波形メモリによる音量の変調 |
| [**UNISON/HARMONY**](/2686V-v4-Manual/chips/common/#unisonharmony) | 同じ音を重ねて厚くする |
| [**UTILITY**](/2686V-v4-Manual/chips/common/#utility) | パラメータの読み書き。**[IM]FM Params** で OPNA / OPN / OPL / OPL3 / OPM の音色を読み込めます（[受け渡し](/2686V-v4-Manual/chips/common/#fm-音源と-opzx7s-の受け渡し)） |

QUALITYの詳細は、[リファレンス](../reference/lists-quality.md) をご参照ください。

## カーブ編集

2686V と OPZX7S では、**値の変化のしかた**を 30 種類以上から選べます。
**OPZX7S プラグインではカーブ編集が標準**で、従来の線形モードには戻せません。

詳しくは ADV タブを参照してください。

## MML 入力

OPM と同じ系統の記号を受け付けます。`AR` `D1R` `D1L` `D2R` `RR` `TL`
`MUL` `MASK` `DT1`（`DT` / `DTO`）`DT2`（`DTT`）。

書き方は [MML 入力](/2686V-v4-Manual/reference/mml/) を参照してください。

## 処理の重さ

出力へ届かないオペレータは計算しません（4.5.0 から）。使わないオペレータを外しておくと、その分
軽くなります。それでも重いときは、SETTINGS の
[負荷を減らす](/2686V-v4-Manual/guide/screen/#負荷を減らす)設定を使ってください。

## オートメーション

OPZX7S が DAW へ出すパラメータの一覧は
[OPZX7S のオートメーション](/2686V-v4-Manual/reference/automation/opzx7/) に
あります。ID・型・範囲・初期値が並びます。
