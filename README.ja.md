# hep-tools

[English](README.md)

素粒子物理のための、6つの小さなアプリです。どれも日本語と英語で使えます。4つは、事象や崩壊を観察したり図を描いたりしながら学ぶためのものです。国内外の学生や教員が、研究機関のアカウントも通信も物理用ソフトもなしに使え、5分の教材から始められます。残りの2つは、ROOT ファイルから論文の図まで、自分のデータを扱うためのものです。

## どれを開けばよい？

### 学ぶ

| やってみたいこと | アプリ | 最初の一歩 |
|---|---|---|
| 水チェレンコフ検出器が粒子を光のリングとして捉える様子を見る | **[HKsim Monitor](https://github.com/wtukeigo/hksim-monitor)** | リングを探し、時刻で色分けし、くっきりしたリングとぼやけたリングを比べる |
| 実際の陽子衝突を見て、粒子の質量を求める | **[ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor)** | ミューオン2本を選び、Z ボソンに近い 92.617 GeV を得る |
| 崩壊が静止系と飛行中でどう見えるかを比べる | **[Decay Explorer](https://github.com/wtukeigo/decay-explorer)** | π⁰ の運動量を上げ、開き角は縮むのに質量は変わらないことを見る |
| ファインマン図を読み、描き、LaTeX で使う | **[Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board)** | e⁺ e⁻ → μ⁺ μ⁻ を読み、交換粒子を変え、`.tex` で保存する |

素粒子物理が初めてなら、HKsim Monitor（検出器に何が見えるか）、Decay Explorer（崩壊でできた粒子から質量が分かる理由）、ATLAS Monitor（測定から粒子へ）、Feynman Drawing Board（反応をどう表すか）の順がおすすめです。

### 自分のデータを扱う

| やってみたいこと | アプリ | 最初の一歩 |
|---|---|---|
| ROOT ファイルの中身を見て、事象を選別し、ヒストグラムを作る | **[ROOT Studio](https://github.com/wtukeigo/root-studio)** | 変数をダブルクリックし、条件を加え、前後を比べる |
| ヒストグラムや CSV を、論文や発表の図に仕上げる | **[Plot Studio](https://github.com/wtukeigo/plot-studio)** | スタイルを選び、比を加え、PDF で保存する |

ROOT Studio のヒストグラムは、そのまま Plot Studio で開けます。

## どこで何が動くか

| | ブラウザだけ（OS は問わない） | macOS 14 以降のアプリ | 追加の環境があれば |
|---|---|---|---|
| **HKsim Monitor** | デモ8事象、視点操作、時刻と電荷、比較、教材 | 同じ | 自分の WCSim ROOT ファイル（PyROOT と対応する WCSim ライブラリ） |
| **ATLAS Monitor** | ATLAS 公開データとシミュレーションの19事象、質量の演習、粒子の学習、クイズ | 同じ | 自分の ATLAS 2020 教育用 ROOT ファイル（uproot と awkward の入った Python） |
| **Decay Explorer** | 3つの崩壊、2つの系、エネルギーと角度、PNG、教材 | 同じ | – |
| **Feynman Drawing Board** | 編集、作例15件、簡単な計算、`.tex` と JSON | 同じ | PDF・PNG・SVG（Node.js と TeX） |
| **ROOT Studio**・**Plot Studio** | – | ソースから、コマンド1つで自分の Mac に作成 | 自分で用意した Python 3.11 以降といくつかのパッケージが常に必要 |

ZIP のダウンロード：[HKsim Monitor](https://github.com/wtukeigo/hksim-monitor/releases/latest) · [ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor/releases/latest) · [Decay Explorer](https://github.com/wtukeigo/decay-explorer/releases/latest) · [Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board/releases/latest)

ソースのみ：[ROOT Studio](https://github.com/wtukeigo/root-studio/blob/main/README.ja.md#導入する) · [Plot Studio](https://github.com/wtukeigo/plot-studio/blob/main/README.ja.md#導入する)

学ぶための4つの ZIP には、ブラウザ用の `Open.html` と Mac 用アプリ（Apple シリコン・Intel）が入っています。アプリは Apple の公証を受けていませんが、ブラウザ版はアプリなしで使えます。

## 表示しているもの

- **HKsim Monitor** の例は、学習用に作った光のデモパターンです。物理シミュレーションでも観測データでもありません。
- **ATLAS Monitor** は、すべての事象に DATA（ATLAS が記録）、MC（ATLAS のシミュレーション）、TOY（教育用モデル）の区別を付けています。事象は CERN Open Data Portal の CC0 1.0 のデータです。非公式のツールで、ATLAS と CERN による承認はありません。
- **Decay Explorer** は、自由粒子の運動学を模式的な線で示します。実測データや崩壊の起こりやすさは表しません。
- **Feynman Drawing Board** の計算は最低次だけで、含まない効果を画面に示します。
- **ROOT Studio** と **Plot Studio** は、作り物の例で始まります。その後は、開いたファイルの数値をそのまま扱います。

## ライセンス

コードは MIT License です。データなどの条件は、各アプリの `THIRD_PARTY.md` にまとめています。
