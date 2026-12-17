# engineering-prompts

ソフトウェアエンジニアリングで利用するAIエージェント向けのスキル。

[Agent Skills](https://agentskills.io) オープン標準に準拠する。1 skill = 1 ディレクトリ + `SKILL.md`。

## 目的

実務で得た知見を skill として言語化し、**判断を効率化する**。調べれば分かる知識を溜める場所ではなく、「どう判断するか」の観点・勘所・型を再利用可能な形にして、評価・改善のサイクルを回す。標準ツールでそのまま使える状態を保つ。

## 何を skill にするか

「調べれば分かる知識」ではなく「実務による判断の知見」を skill にする。

**skill にする**

- 判断・意思決定の型（トレードオフの検討、観点の抜け防止、勘所）
- 実務・経験から得た暗黙知で、検索や公式ドキュメントでは一次的に得られないもの
- 繰り返し使うワークフロー・レビュー観点・チェックリスト（属人化を解きたいもの）

**skill にしない**

- 調べれば分かる事実・リファレンス（API 仕様、言語構文、公式ドキュメントの写し）→ 一次ソースへのリンクで足りる
- 判断を伴わない単なる情報の羅列
- 一度きり・使い捨ての手順

**迷ったら**: 「検索や公式ドキュメントで代替できるか？」を問う。代替できるならリンクで足り、skill にしない。代替できない「判断の型・観点・勘所」なら skill にする。

## なぜ Agent Skills 標準か

[Agent Skills](https://agentskills.io)（Anthropic が策定したオープン標準）を唯一のスキーマとして採用している。

- **1 skill = 1 ディレクトリ + `SKILL.md`** の単純な単位で、知識・チェックリスト・テンプレートをすべて表現できる。
- **プログレッシブ・ディスクロージャ**により、メタ情報 → 本体 → 詳細の3段で必要な分だけ読み込め、コンテキスト消費を抑えられる。
- **ポータビリティ**。Claude Code / claude.ai / Agent SDK など標準対応ツールでそのまま読み込める。

## ディレクトリ構成

```
engineering-prompts/
├── skills/            # 各 skill を格納
│   └── <name>/
│       ├── SKILL.md   # 必須。概要・いつ使うか・判断基準・手順
│       └── reference/ # 任意。詳細・具体値・テンプレート・チェックリスト
├── AGENTS.md          # エージェント向けの作業ガイド
└── README.md
```

## skill 一覧

| skill | 概要 |
|---|---|
| [technical-review](skills/technical-review/SKILL.md) | コード・設計文書の技術判断をレビューする観点と進め方 |
| [review-triage](skills/review-triage/SKILL.md) | レビュー依頼を、詳しく見るもの・把握だけ・定型に仕分け、1 件を 1 分ほどで頭に入る形にまとめる |
| [adr](skills/adr/SKILL.md) | アーキテクチャ決定記録の原則とテンプレート |
| [guideline-authoring](skills/guideline-authoring/SKILL.md) | ガイドライン（活動の進め方）を、境界・フロー・判断の軸・関係者・ケーススタディで作る |
| [design-principles](skills/design-principles/SKILL.md) | 原則（価値基準の優先順位と、領域の技術基準）を、接地先・収録基準・適用例で作る |
| [requirements-engineering](skills/requirements-engineering/SKILL.md) | 要求を要件と制約に分け、判定できる合格基準と根拠のトレースまで書いてレビューする |
| [tech-catch-up](skills/tech-catch-up/SKILL.md) | 新しい技術を、公式ドキュメントで裏を取りながら、なぜあるかと入れたら何が起きるかまで、設計の判断に使える深さで理解する |
| [system-specification](skills/system-specification/SKILL.md) | システムがいまどうなっているかを 9 ファイルの仕様書にまとめ、コードを根拠に書き、印刷できる形にする |
| [architecture-strategy](skills/architecture-strategy/SKILL.md) | アーキテクチャ戦略・戦略レビュー |
| [event-storming](skills/event-storming/SKILL.md) | ドメインイベントを時系列に並べ、業務の流れ・ルール・境界を見つける |
| [strategic-design](skills/strategic-design/SKILL.md) | サブドメインをコア・支援・汎用に分類し、投資と境界づけられたコンテキストを決める |
| [context-mapping](skills/context-mapping/SKILL.md) | コンテキストどうしとチームどうしの関係を地図に描き、上流・下流と関係の型を決め、問題を見つけて変える順番を決める |
| [team-mvv](skills/team-mvv/SKILL.md) | チームの MVV を、届ける相手・判断できる Vision・トレードオフとしての Values で決め、過去の判断に当てて確かめる |
| [technical-writing](skills/technical-writing/SKILL.md) | 文章・ドキュメントの執筆とレビュー |
| [fact-verification](skills/fact-verification/SKILL.md) | 主張を根拠と一次ソースに当たり直して確かめる裏取り・敵対的検証 |
| [social-filter](skills/social-filter/SKILL.md) | 発言や文章を出す前に、人を傷つけないか・炎上しないかを点検し、言いたいことを残して直す |
| [talk-preparation](skills/talk-preparation/SKILL.md) | 社外イベントの登壇を、イベントの把握からスライド構成・想定問答まで準備する |
| [cfp-writing](skills/cfp-writing/SKILL.md) | 登壇の提案（CFP）を、ネタを文章にしてから採択する側が判断できる形で書く |
| [logical-thinking](skills/logical-thinking/SKILL.md) | 問いに対する主張を言い切り、根拠とのつながりと隠れた前提を点検する |
| [critical-thinking](skills/critical-thinking/SKILL.md) | 主張・提案・自分の判断を、証拠の強さと別の説明から吟味し、どこまで信じるかを決める |
| [structuring](skills/structuring/SKILL.md) | 目的に合った軸で漏れと重なりなく分け、階層と粒度をそろえて並べる |
| [abstraction](skills/abstraction/SKILL.md) | 具体例から型を取り出し（抽象化・汎用化）、抽象的な言葉を具体に戻す |
| [systems-thinking](skills/systems-thinking/SKILL.md) | 原因と結果が循環する問題を、ループと遅れの構造で捉えて効く場所を選ぶ |
| [problem-framing](skills/problem-framing/SKILL.md) | 現象・問題・原因・課題を分け、答えの出せる問いと解く順番を決める |

## 規約

skill を追加・編集するときの規約。

### 分類は skill 1種のみ

分類軸は「AI のモード」ではなく「能力・トピック」。役割・チェックリスト・成果物テンプレートも skill として表現する。

- 役割 → その役割が行うワークフローを skill にする
- チェックリスト → 該当トピック skill の `reference/*.md`
- 成果物テンプレート → 該当トピック skill の `reference/template.md`

### トピック単位でまとめる

密接に関連する概念は 1 skill に統合し、`reference/` で分割する。細かく割りすぎると、常時コンテキストに載るメタ情報が肥大化する。統合しても `description` に内包トピックをキーワードとして列挙し、自動発火の精度を保つ。

### skill 名の付け方

単一の凝集した概念にする。`A-and-B` のように 2 概念を連結した名前は避ける。連結したくなったら、統合しすぎかトピックの切り出しを誤っているサインとして見直す。

### フロントマター

```yaml
---
name: <ディレクトリ名と一致>
description: <何をする skill か＋いつ使うか。冒頭に主用途、続けてトリガーとなる語>
---
```

- フロントマターは `name` と `description` の 2 つだけ。
- `description` に半角の「`: `」（コロンと空白）を入れない。YAML として読めなくなり、skill が読み込まれない。トリガーとなる語は末尾に「〜, 〜 で発火する。」と書く。
- 出典があるときは本文末尾の「一次ソース」節に置く。

### SKILL.md の書き方

- 冒頭に概要と「いつ使うか」。続けて判断基準・手順。
- **500 行以内**を目安とし、詳細・具体値・テンプレート・チェックリストは `reference/*.md` へ逃がす。
- 手順は「やること」を番号付き、「守ること」を箇条書きで書く。
- 日本語は直書きする（ユニコードエスケープを使わない）。
- 特定の出典から導いた skill は、末尾に「一次ソース」節を置く。実務から抽象化した skill には置かない（後付けで並べると出典を偽ることになる）。

標準書式（`name` + `description`）の検証ゲートは持たず、人手・エージェントで守る。エージェント向けの作業手順は [AGENTS.md](AGENTS.md) を参照。
