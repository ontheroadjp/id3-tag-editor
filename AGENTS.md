<!-- BEGIN core-toolkit-for-claude (install.sh) -->
# AGENTS.md

このファイルは AI 運用の起点となる情報をまとめる。AI エージェントがこのリポジトリで作業する際はここを先に読む。
指示がない限り日本語で対応すること。

## リポジトリ情報の起点

- 調査は `docs/.ai/repo.profile.json` と実コードから始め、`primary_docs.investigation` が指す `docs/design_decisions.md` があれば必要箇所を読む。旧文書を指す場合も旧文書は起点・同期対象にせず /rebuild-docs を案内する。
- 保存基準は「コードから分からないか」。複数ファイルにまたがる設計判断と理由、却下案、外部ツール・サービスの制約、コードにないセットアップ手順だけを設計判断文書に残す。局所的な理由はコード近傍へ。L0・候補キュー・機械用 profile は各専用手順で扱う。
- `README.md` は人間向けの入口であり、起動時に必ず読む必要はない（必要な場合のみ参照する）。

## インストール済み toolkit 資産の参照

workflow や skill 内の `commands/<name>.md`・`templates/<name>.md`・`playbooks/<name>.md`・`principles/<name>.md`・`scripts/`・`hooks/lib/session-paths.sh` は toolkit 資産を指す。対象リポジトリの `.toolkit/` を起点に読む（例 `.toolkit/commands/<name>.md`）。委譲先にも同じ起点を渡す。

`playbooks/`（作業の種類ごとの進め方）と `principles/`（設計判断の基準）も、`commands/` と同じ階層にある。`/task`、プランを比べる `/task-manager`、`/review-merge` のレビュアー、`/mtg` が、それぞれ `principles/INDEX.md` から選んで読む（Playbook は `/task` のみ）。

対象リポジトリ自身の `commands/` は toolkit 仕様として扱わない。テンプレートは `.toolkit/templates/`（`issue.md` / `pr.md` / `readme.md` / `log_ai_mistakes.md` / `log_workflow_stops.md`）。

## Custom / Command の使い分け（AI向けルール）

**方針や実装境界の対話的検討は `/mtg`、それ以外の単一・複数（1〜3件）issue 実装は直ちに `/work` を呼ぶこと。** ユーザーが `/work-host` を明示した場合を除く（AI の判断では選ばない）。各コマンドの詳細仕様は該当 `commands/<name>.md` を正本とする。

| コマンド | 役割・呼び出し境界 |
|---|---|
| `/work` (`work.md`) | 1〜3 issue の唯一の実装入口。atomic preflight・routing・最終 cleanup を所有。worker とレビュアーは必ずコンテナで動かす（issue 番号は省略可） |
| `/work-multi` (`work-multi.md`) | 並行セッション用の隔離 worktree 入口（全並行セッションで使用）。中身は `/work` と同一 |
| `/work-multi-auto` (`work-multi-auto.md`) | `/triage-issues` が提示した上位5件からユーザーが選んだ1〜3件を、`/work-multi`（`--no-worktree` 指定時は `/work`）で実装して終了する入口 |
| `/work-host` (`work-host.md`) | 復旧用。issue 1件を確認から merge・close までホストだけで完了する独立した入口（ユーザーの明示指示のみ。Docker と `/work` に依存しない） |
| `/mtg` (`mtg.md`) | `agenda` issue の人間主導の対話・議事録。`/new-issue` や close は人間の明示指示のみ |
| `/new-issue` (`new-issue.md`) | 任意の pre-`/work` 入口。アイデアから整形済み issue を作成（実装は行わない） |
| `/triage-issues` (`triage-issues.md`) | open issue を現状と照合し、着手できる上位5件を実装順に、不要な issue を別枠のクローズ候補として提示する入口（クローズは承認後のみ。実装は行わない） |
| `/how` (`how.md`) | 仕組み・実行フロー・置き場所を実コードから解説する read-only 調査（`/work` 非経由） |
| `/why` (`why.md`) | 設計理由・経緯を commit・PR などの記録から答える read-only 調査（`/work` 非経由） |
| `/task-manager` (`task-manager.md`) | `/work` から accepted issue（1〜3件、または issue 番号のない1件の作業）を受け、承認の中継・push・PR 作成・レビュー・merge を行う internal orchestrator（直接起動しない） |
| `/task` (`task.md`) | すべての実装に使う唯一の実装フロー。`/task-manager` が起動するコンテナ worker が実行し、handoff を返す |
| `/review-merge` (`review-merge.md`) | 単発 read-only PR レビューと approve 後の squash merge・`close-issue` の正本。CI・merge・`main` 同期の共通手順も所有（`/work` 非経由） |
| `/close-issue` (`close-issue.md`) | issue および全 sub-issue が closed な親 chain を close するスタンドアロン入口（`/work` 非経由） |
| `/docs-sync` (`docs-sync.md`) | git diff を事実として docs を最小更新（記録対象がなければ変更なし） |
| `/init-docs` (`init-docs.md`) | profile と設計判断文書を初期化。既存 L0 は一切変更しない |
| `/rebuild-docs` (`rebuild-docs.md`) | 肥大化・陳腐化した `docs/` を L0 保護・承認付きで整理し `/init-docs`（doc-only）で再正規化するスタンドアロン入口 |
| `/concept-maker` (`concept-maker.md`) | `docs/.ai/l0_candidates.md` からユーザー承認付きで L0 へ追記し、PR 経由で merge する唯一の経路 |

## 重要な設計原則

- **配布資産の原則**: 本リポジトリを SSOT とし、対象リポジトリへ symlink 配布する（ユーザー全体設定は `install_global.sh`）。
- **L0（`docs/L0_concept/`）は 100% ユーザー管理**: AI の直接編集禁止。追記は `/concept-maker`（承認付き）のみ、`/init-docs` は未存在時の初回作成のみ。
- **実装経路は1つ**: 規模や docs 変更の要否にかかわらず、実装は issue に紐づけて `/task` で行う（`agenda` → `/mtg`）。ユーザーが `/work-host` を明示した場合を除く。
- **task のコミット形式**: `<type>(#<issue number>): <short description>`（Conventional Commits）。
- **安全・事実優先**: ワークスペース退避は stash（破壊的操作禁止）。`git diff` が事実であり、AI の要約は補助情報。
- **承認済みプランからの逸脱（Phase 1 の実装中のみ）**: 実装中に承認済みの方法・範囲・完了条件に従えない場合は、事後報告せず停止して再承認を得る。Phase 2 以降の異常とリポジトリ外操作は再承認ではなく停止して報告する（`commands/task.md` 参照）。規模・難しさ・リスクは黙って代替する理由にならない。ユーザー決定はプランと PR 本文に記録し、逸脱・未達は PR 本文と最終報告の先頭で事実どおり報告する。

## リポジトリへの操作ルール（必須）

### ファイル編集・追加・削除の操作
**ファイルを編集・追加・削除する際は、必ず `/work` を実行すること。** 直接編集は禁止。ユーザーが `/work-host` を明示した場合は、その手順で編集する。

### 一時ファイルの作成
一時ファイルは原則 `/tmp/claude-code-kit/$SESSION_ID/` 配下のみに作成する（`/tmp` 直下は禁止、削除は OS の `/tmp` ポリシーに委ねる。Stop hook は完了時に state 領域のみ削除する）。永続成果物は作業計画で明示したリポジトリ内パスに置く。

### 安全性が実行時変数に依存する危険操作（resolve-then-embed）
`rm` 等の危険操作の対象パスが shell 変数に依存する場合、変数参照のまま実行せず2段階に分ける（`hooks/auto-approve-readonly.sh` の静的判定のため）:
1. **解決ステップ**: 値を得る read-only コマンド（例: `echo "$SESSION_APPROVED"`）を実行する。
2. **実行ステップ**: 得た値を変数ではなく**リテラル文字列**で次コマンドに埋め込む（例: `rm -f "<絶対パス>"`）。

### 絞り込み読み（citation-based narrowed read）の検証
`docs/design_decisions.md` 等の大きい集約 doc は全文 Read せず、見出しを Grep で特定してから該当範囲のみ読む。citation（`根拠: <file>:<line-range>`）や見出し grep に基づく絞り込み読みでは、読み取った内容が期待する目印（見出し・関数名・キーワード等）を実際に含むか確認してから信頼する（stale citation 対策）。含まれない場合は Glob/Grep で再検索または全文 Read にフォールバックし、起点 doc が古い可能性を報告する。

### /work フロー対象外の操作（git 管理操作）
以下は実行前に理由を説明し、ユーザーの明示的な確認を取ること:
- git 履歴の書き換え（`filter-repo` / `filter-branch` 等）
- `git push --force`
- ブランチの強制削除（`git branch -D`）
- その他、不可逆または共有状態に影響する git 操作
<!-- END core-toolkit-for-claude (install.sh) -->

## Local Tooling Environment

Observed by /init-docs: gh 2.102.0（GitHub 認証済み）、node v24.16.0、npm 11.13.0。Node は mise のインストール先から検出された。

- npm 操作前に `node --version` と `npm --version` を確認する。
- gh の互換性エラー時は `gh --version` を確認し、更新できない場合は `gh api` または GitHub Web UI を検討する。
- gh、Node.js、npm をユーザー確認なしにインストール・更新しない。
