# hep-tools

[English](README.md)

事象を観察したり図を描いたりしながら素粒子物理を学ぶ、3つの小さなアプリです。国内外の学生や教員のために作りました。研究機関のアカウント、通信、物理用ソフトは要りません。どれも日本語と英語で使え、5分の教材から始められます。

## どれを開けばよい？

| やってみたいこと | アプリ | 最初の一歩 |
|---|---|---|
| 水チェレンコフ検出器が粒子を光のリングとして捉える様子を見る | **[HKsim Monitor](https://github.com/wtukeigo/hksim-monitor)** | リングを探し、時刻で色分けし、くっきりしたリングとぼやけたリングを比べる |
| 実際の陽子衝突を見て、粒子の質量を求める | **[ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor)** | ミューオン2本を選び、Z ボソンに近い 92.617 GeV を得る |
| ファインマン図を読み、描き、LaTeX で使う | **[Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board)** | e⁺ e⁻ → μ⁺ μ⁻ を読み、交換粒子を変え、`.tex` で保存する |

素粒子物理が初めてなら、HKsim Monitor（検出器に何が見えるか）、ATLAS Monitor（測定から粒子へ）、Feynman Drawing Board（反応をどう表すか）の順がおすすめです。

## どこで何が動くか

| | ブラウザだけ（OS は問わない） | macOS 14 以降のアプリ | 追加の環境があれば |
|---|---|---|---|
| **HKsim Monitor** | デモ8事象、視点操作、時刻と電荷、比較、教材 | 同じ | 自分の WCSim ROOT ファイル（PyROOT と対応する WCSim ライブラリ） |
| **ATLAS Monitor** | ATLAS 公開データとシミュレーションの19事象、質量の演習、粒子の学習、クイズ | 同じ | 自分の ATLAS 2020 教育用 ROOT ファイル（uproot と awkward の入った Python） |
| **Feynman Drawing Board** | 編集、作例15件、簡単な計算、`.tex` と JSON | 同じ | PDF・PNG・SVG（Node.js と TeX） |

ZIP のダウンロード：[HKsim Monitor](https://github.com/wtukeigo/hksim-monitor/releases/latest) · [ATLAS Monitor](https://github.com/wtukeigo/atlas-monitor/releases/latest) · [Feynman Drawing Board](https://github.com/wtukeigo/feynman-drawing-board/releases/latest)

配布物には、ブラウザ用の `Open.html` と Mac 用アプリ（Apple シリコン・Intel）が入っています。アプリは Apple の公証を受けていませんが、ブラウザ版はアプリなしで使えます。

## 表示しているもの

- **HKsim Monitor** の例は、学習用に作った光のデモパターンです。物理シミュレーションでも観測データでもありません。
- **ATLAS Monitor** は、すべての事象に DATA（ATLAS が記録）、MC（ATLAS のシミュレーション）、TOY（教育用モデル）の区別を付けています。事象は CERN Open Data Portal の CC0 1.0 のデータです。非公式のツールで、ATLAS と CERN による承認はありません。
- **Feynman Drawing Board** の計算は最低次だけで、含まない効果を画面に示します。

## ライセンス

コードは MIT License です。データなどの条件は、各アプリの `THIRD_PARTY.md` にまとめています。
