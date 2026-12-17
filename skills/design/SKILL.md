---
name: design
description: ロジックを含む依頼の境界（関数・モジュール・クラス・CLI など）を設計する。境界ごとに責任・Input / Output を書き、最後に Mermaid の Node Graph を載せる。/taskman から呼ばれ、出力の設計は /changegraph に渡る。DB スキーマとインフラには使わない。
argument-hint: "[やりたいこと | #issue]"
---

# design — 境界の連なりでコードを設計する

目的：後から読んだ人が、データの出どころと行き先を追えるコードにする。

原則（harness の「コード設計」節から移した。harness は本 skill を指す）
- 対象はコード。DB スキーマとインフラは対象外
- できる限りすべてを関数として表す。どの境界も「Input を受け取り Output を返すもの」とみなし、全体はその連なり（`X → a → x → b → y → c → z`）で表す
- 境界とは、名前を付けて他から呼ばれる・参照されるもの（関数・モジュール・クラス・CLI など）。ロジックを含むものを作るときは、先に設計を書く

## 手順
1. 全体を 1 行で書く：全体の Input → 最終的な Output。
2. その間を境界の連なりに割る。各境界を「新規 / 既存で Input・Output が変わる / 既存で変わらない」に分ける（変わらないものは名前だけ書く）。
3. 新規と、Input・Output が変わる既存の境界ごとに、`boundaries.tsv`（scratchpad。形式は `/datadoc`）に 1 行書く。列は 境界 / 区分（新規・変更）/ 責任 / Input / Output。Input / Output にはオブジェクトの名前を書き、スキーマは書かない。名前の横に（）で、どういうものかを 1 分で読める短さで必ず添える。
4. 隣り合う境界の Output と Input が一致しているかを確認する。ずれていたら 2 に戻る。
5. Node Graph を Mermaid で `flow.mmd`（scratchpad）に書く。境界をノード、データの受け渡しを矢印にし、矢印にはデータの名前を付ける。
6. 表と本文を作って渡す。会話に通すのはファイルのパスと URL だけ。生成物（md・HTML）は読み戻さず、貼り直さない。
   - 本文：`head.md`（Purpose と AsIs ToBe。短い文章なので自分で書く）、`datadoc boundaries.tsv --md -o table.md`、`flow.mmd` を囲んだ mermaid ブロックを `cat` でつないで `body.md` にする。Issue か PR には `--body-file body.md` で渡す。
   - ブラウザ：`datadoc boundaries.tsv --html -o table.html` を作り、`/graphlocal` を `flow.mmd --body table.html` で起動して URL を渡す。
   - チケットが要るときは harness.json の tickets に従う（Jira なら `/jira-task`）。どれも無ければ `body.md` のパスをユーザーに渡す。

## テンプレート（body.md の形）
    ## Purpose
    目的：<1〜2行>

    ## AsIs ToBe
    - AsIs：注文の下書き → save → 確定した注文（新規なら「なし」）
    - ToBe：注文の下書き → validate → 検証済みの注文 → save → 確定した注文

    ## Boundaries
    （boundaries.tsv から作った表）

    ## Node Graph
    （flow.mmd の mermaid ブロック）

boundaries.tsv の例（タブ区切り）

    境界	区分	責任	Input	Output
    validate	新規	注文が受け付けられる状態かを確かめる	注文の下書き（ユーザーが入力した、未検証の注文）	検証済みの注文（必須項目と在庫を確認し終えた注文）

flow.mmd の例

    flowchart LR
      draft([注文の下書き]) --> validate
      validate -- 検証済みの注文 --> save
      save -- 確定した注文 --> done([完了])

## やらないこと
- Task への分割（`/changegraph` の仕事）。
- 既存の境界の内部を設計し直す。
