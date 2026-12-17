---
name: migration-specs
description: 移行（VM・OS の入れ替え）の spec を、決まった書式（Purpose → Goal and Scope → Constraints → Changes → Flow → Diagram → Workload → Acceptance Criteria → Residual Risks）で書く・直す・検査する。移行の spec や手順書の前半を作るとき、既存の spec をこの書式にそろえるとき、「migration-specs」「移行の spec」と言われたときに使う。
argument-hint: "[新規 <移行の説明> | check <file>]"
---

# migration-specs — 移行の spec を決まった書式で書く

責任は、移行の spec（何を確かめれば OK か）をこの書式どおりに書き、書式から外れたところを直すところまで。作業方法（コマンドの手順）は扱わない。spec の後ろに別のセクションとして書く。

## 書式（この順）

書式は上限で、全部を書く必要は無い。生成物（spec・手順書・補足の資料）と状況（移行の大きさ、決まっている度合い）に合わせて、要るセクションと行だけを書き、情報の濃度を変える。使うセクションは、この順と名前にそろえる。

````
## Purpose
<1 文。何が、移行後も同じように動くようにするか>

## Goal and Scope

### Goal
- <この資料で確かめ終わる状態。一部の Job・テストだけで確かめるなら、何で確かめるかを書く>

### Scope
- <何を確かめるか。1 行ずつ>

### Out of scope
- <確かめないもの。`、` で並べる。出力の正しさ・プログラムのバグは必ずここ>

## Constraints
1. <移行の間ずっと守る条件。破ると本番に影響が出るものだけ>

## Changes
| Layer | Item | Current | Target |
|-|-|-|-|
| <Layer> | <移行で変わるもの> | <移行元> | <移行先> |

## Flow
1. <段。番号は Diagram から参照する>

## Diagram
```mermaid
flowchart LR
  <Flow の段を 1 つずつ箱にし、各段で入れる Layer・Workload と、検証の段で確かめる Stage を箱に書く>
```

## Workload
| Workload | Kind | Content | Pass (before) | Pass (after) |
|-|-|-|-|-|

## Acceptance Criteria
| Stage | Check | Run | Pass (before) | Pass (after) |
|-|-|-|-|-|

## Residual Risks
- <Acceptance Criteria で確かめないリスク。1 行ずつ>

<（作業方法の後、資料の最後）>
## Appendix: Residual Risks
| Risk | Impact (blast radius) | Time to Detect | Rollback | Time to Recover |
|-|-|-|-|-|
````

## 規則

**言葉**
- セクション名・表の列名・Layer の名前は英語。本文とマスの中身は日本語
- 同じものは同じ言葉で呼ぶ（例：「秘密情報」と「認証」を混ぜない。層は名前で参照し、略号を使わない）

**この資料の範囲だけを書く（重要）**
- 後のフェーズで対応すること・後のフェーズの資料（別の資料へのリンク、「〜のフェーズで行う」）は書かない。この資料で行わないものは Out of scope に名前だけ書く

**概要と詳細を混ぜない（重要）**
- 概要のセクション（Flow・Diagram・表）は、何をするかだけを書く。名前・置き場・やり方（ディスク名、コマンド、オプション）は詳細のセクション（Procedure）に書く

**補足を書かない（重要）**
- 理由・経緯・仕組みの説明（「〜のため」「〜で確かめた」）、他のセクションと同じこと、書かなくても分かること（「上から流す」「1 つの番号で 1 つの処理」）は書かない。聞かれたら答える
- 残すのは、読み手がそれ無しでは動けない・判定できないことだけ（流す時刻、期待の値、止める条件）

**手順の文を書かない**
- 表の前後に「どの順で確かめるか」「何が OK の上で確かめるか」のような手順の文を書かない。手順は作業方法に書く
- Purpose は 1 文だけ。方法（層を足す、最後に入れる）は書かない

**Goal and Scope**
- Goal は、この資料で確かめ終わる状態を、観測できる言葉で書く。全部の Job を確かめないときは「一部で確かめる」ことと、何で確かめるか（テスト・代表の Job）を書く
- 確かめるのは「動くか」まで。出力の正しさ・Job ごとの結果の比べは Out of scope

**Changes**
- Constraints の直後に置き、移行の前後で何が変わるかを 1 つの表で見せる
- 行は変わるもの（OS・Runtime の版、入れ方・置き場、起動のしかたなど）。変わらないが誤解されやすいものは Target に「同じ」と書いてよい
- Layer は次から選ぶ：Instance、OS、Runtime、Library、Code、Data、Secret、Workload（Instance は VM そのもの。Runtime は言語の処理系とパッケージ管理。Data は「プログラムが読み書きするもの（コード・設定・秘密情報以外）」。Workload は luigid・cron など、プログラムを動かす仕組み）。行は Layer の順に並べる
- マスは一言。理由や手順は書かない。並べるときは `、`。当てはまらないマスは `—`

**Constraints**
- 守る条件だけを書く。手段は括弧で短く添えるだけ。確かめ方・門（Gate）は書かない
- Flow より前にあるので、Flow の段の番号を使わない。「本番に切り替えるまで」「コピーした後」のように言葉で書く

**Diagram**
- 図は 1 つ（mermaid の flowchart LR）。目的は「どの段で、どの Layer・Workload を入れ、どの Stage を確かめるか」を見せることだけ
- 箱の番号・名前は、Flow・Changes・Workload・Acceptance Criteria と同じものを使う。図にだけ出てくる言葉を作らない

**Workload**
- 部品が揃った上で、プログラムを動かす仕組みがある状態かを見る
- Kind は「常駐」（動かし続ける）か「定期」（決まった時に動かす）。1 つの表に並べる
- 切替前に起動してはいけないもの（多くは定期）は、Pass (before) を「無い」にする（Constraints と合わせる）

**Acceptance Criteria**
- 段階は「土台が動く → 代表の Job が動く（外部を呼ばないもの・外部のサービスを呼ぶもの）」の順
- 切替前と切替後で合格が違うものは、Pass (before)・Pass (after) に分ける
- 表の下の注記は、表から分からないことと【未決】【未確定】だけ

**Pass のマス**
- 観測して合否が決まる言葉にする（「差が効かない」のような、判定できない言葉にしない）

**Residual Risks**
- Acceptance Criteria で確かめないものだけ。Acceptance Criteria と重なる行は書かない
- リスクだけを箇条書きにする。影響・検知・戻し方・戻す時間は、資料の最後の Appendix: Residual Risks の表に参考として書く

**未決の書き方**
- 選ぶもの・決めるもの（方式、代表の Job）は【未決】、数値・名前・パスが決まっていないものは【未確定】、動きを確かめていないものは【未確認】

## 手順

1. 新規：移行の説明（移行元・移行先・止められない条件）を読み、書式どおりに書く。足りない情報は【未決】【未確定】で置き、聞かない。
2. check：ファイルを読み、下の検査を全部して、外れたところを「場所｜問題｜直し方」の表で出す。ユーザーの OK を得てから直す。
3. 書いた・直した後は、必ず下の検査をもう一度する。

## 検査

- 使ったセクションの順と名前が書式どおり（使わないセクションがあってよい）
- Changes が Constraints の直後にあり、列が Item・Current・Target
- 後のフェーズで対応すること・後のフェーズの資料へのリンクが無い
- Flow・Diagram・表に、詳細（名前・置き場・やり方）が無い
- 理由・経緯の説明、他のセクションと重なる文、書かなくても分かる文が無い
- Purpose と表の前後に、手順の文が無い
- Changes の Layer が決まった名前で、マスが一言
- Constraints に Flow の段の番号が無い
- Diagram の箱が Flow の段と 1 対 1 で、入れる Layer が Changes の Layer と、入れる Workload が Workload の表と、確かめる Stage が Acceptance Criteria と合う
- Workload の Kind が「常駐」か「定期」。Pass (before) の「無い」が Constraints と合う
- Pass のマスが、観測して合否が決まる言葉
- Residual Risks が箇条書きで、詳細の表が資料の最後の Appendix: Residual Risks にある
- Out of scope に入れたもの（出力の正しさなど）を、Acceptance Criteria で確かめていない
- 同じものを違う言葉で呼んでいない。セクション名・列名・Layer 名が英語

## やらないこと

- 作業方法（コマンド）を書く
- 環境に固有の値（VM 名、ユーザー名、project）をこの SKILL に書く。spec の中には書いてよい
