<!-- BEGIN core-toolkit-for-claude (install.sh) -->
# CLAUDE.md

このファイルは AI 運用の起点となる情報をまとめる。AI エージェントがこのリポジトリで作業する際はここを先に読む。
指示がない限り日本語で対応すること。

## このリポジトリについて

作業開始時に `README.md` の以下のセクションを読み、リポジトリ固有のコンテキストを把握すること:

- **Features**: アクティブな機能・コマンド一覧
- **Design Principles**: 守るべき設計制約
- **Usage**: run/test/build コマンド・開発手順

## インストール済みコマンドの参照

workflow や skill 内の `commands/<name>.md` は toolkit のコマンド仕様を指す。対象リポジトリの root にある `commands/` ではなく、実行 agent のインストール先から読む: Claude Code は `.claude/commands/<name>.md`、Codex CLI は `.codex/commands/<name>.md`。委譲先へも同じコマンド root を渡す。対象リポジトリ自身の `commands/` は toolkit の仕様として扱わない。

## Custom / Command の使い分け（AI向けルール）

**重要: 方針や実装境界の対話的な検討は `/mtg`、それ以外の単一・複数 issue 実装は直ちに `/work` を呼ぶこと。`/work` は1〜3 issueのatomic preflight、project-wide context、routing、cleanupを所有する唯一の実装入口である。単一 issue の `/task` は ready PR 作成後、親エージェントが新規サブエージェントでレビュー（最大3回）して問題なければ squash merge しローカル main へ取り込む。複数 issue は internal `/task-manager` が delegated `/task` workers を管理し、同じレビュー・merge を親として入力順に行う。`agenda`・入力順内で解決できない blocked・conflicting issueを含むbatchはmutation前に停止する。`/mtg` は `/new-issue` を自動実行せず、ユーザーの明示指示でのみ起案へ進む。漠然としたアイデアから issue を作成したい場合のみ任意で `/new-issue` を先に使う。`/docs-sync` が L0 昇格候補ありを案内した場合のみ任意で `/concept-maker` を使う。**

- **work.md**: 1〜3 issue の唯一の実装入口。全 input を mutation 前に検証し、project context を一度だけ取得する。単一 work は task/patch、複数 issue は task-manager へ委譲し、最終 workspace/stash cleanup も担う。
  - `agenda` label の issue → mtg.md を Read し、人間主導の対話を進める（実装・branch 作成は行わない）
  - docs 変更不要 → patch.md を Read して patch フロー（issue/PR なし、branch + commit → ユーザーが ff-merge）
  - docs 変更あり → task.md を Read して task フロー（issue 自動生成 → 実装 → /docs-sync → ready PR）
  - ready issue が2〜3件 → task-manager.md へ complete context を渡し、delegated task workers を起動
- **work-multi.md**: `/work` と全く同じワークフローを、`EnterWorktree` で作成した専用 worktree 内で実行する明示的 opt-in 入口（issue #296）。複数セッションが同じ working tree を共有すると `git checkout` が他セッションの作業中ファイルを書き換える衝突が起こり得るため、意図的に並行セッションを走らせるとわかっている場合に使う。**「2セッション目以降だけ隔離すればよい」という判断はしない** — どのセッションが「隔離不要な primary」かを常に追跡するのは同種の人為ミスの温床になるため、並行実行するバッチが分かった時点で、最初のセッションを含む全セッションで `/work-multi` を使う。通常の単一セッション作業では引き続き `/work` を使う（overhead なし）。必要な untracked・ignored path だけを明示的に symlink する。リンク先は読み取り専用とし、書き込みが必要なものは worktree 内に独立して作成する。
- **mtg.md**: `agenda` label の issue を、人間と AI が対話して進める。必要時に Facts / Assessment / Opinions / Proposals を用いて論点を具体化するが、方向性・実装範囲・close は人間だけが決定する。`/new-issue` はユーザーの明示指示でのみ実行する。
- **new-issue.md**: 漠然としたアイデアから 1 件または複数件の整形された issue を生成する任意の pre-`/work` エントリポイント。issue 作成のみで実装は行わない。
- **triage-issues.md**: open issue を現状 docs と照合し、stale / inconsistent / duplicated / unclear / ready に分類するスタンドアロン入口。issue 操作はユーザー承認後のみ行う。
- **task-manager.md**: `/work` から検証済み2〜3 issueを受ける internal orchestrator。delegated `/task` workers の plan approval を独立管理し、worker の Ready PR handoff 後は親として `task.md` Phase 3 のサブエージェントレビュー（最大3回）・squash merge・ローカル main 取り込みを入力順に行い、stateを `/work`へ返す。
- **task.md**: ordinary/delegated共通のissue-specific実装フロー。delegated modeは `/work` contextを再利用し、同じworkerがplanからdocs同期・Ready PRまで進み handoff して待機する（レビュー・merge・parent cleanup は行わない）。通常モードでは Ready PR 作成後に親エージェントとして Phase 3（サブエージェントレビュー最大3回 → squash merge → ローカル main 取り込み）まで実行する。
- **review-merge.md**: 任意の既存 PR（`/task` 以外で作成した PR を含む）を、`task.md` Phase 3 と同じルール（新規コンテキストのサブエージェントレビュー最大3回 → approve なら squash merge → ローカル main 取り込み）で処理するスタンドアロン入口。`/review-merge #N` の明示呼び出し自体が merge 承認。`/work` のルーティングには組み込まない。
- **close-issue.md**: issue を close し、native sub-issue の親の sub-issue が全て closed なら親 chain も close するスタンドアロン command。判定は GitHub API の sub-issue 状態のみ。`review-merge.md` と `task.md` Phase 3 の merge 後に呼ばれる（task-manager は各 issue の merge 後）。親 chain の番号は、呼び出し元（`/task` Phase 3 と `/review-merge`）が merge 後に解決して渡す（session-approved は Phase 1 のガードだけで、親 chain を含めない）。`/work` のルーティングには組み込まない。
- **patch.md**: ドキュメント変更を伴わない軽微な修正に特化。issue/PR 不要。branch + commit → ユーザーが main へマージ。スコープが広がった場合は /task へエスカレーション。
- **docs-sync.md**: git diff を事実として docs を最小更新する。HARD STOP 時は /init-docs の documentation-only mode を自動実行し、完了後に同期を再開する。push・Ready PR 作成は /git-pr が担う。L0（`docs/L0_concept/`）には書き込まず、L0 相当の記述を検知した場合は候補を `docs/.ai/l0_candidates.md` に積んで /concept-maker の実行を案内するに留める。
- **init-docs.md**: repo の実態把握と設計ドキュメント再構築。重い初期化。docs-sync が説明不能になった時点でここに戻る。L0（`docs/L0_concept/`）は存在しない場合のみ新規作成し、既に存在する場合は再実行時も一切変更しない。
- **concept-maker.md**: `docs/.ai/l0_candidates.md` に溜まった L0 昇格候補を、ユーザーとの壁打ちと明示的承認を経て L0 へ追記する唯一の経路。スタンドアロン入口で `/docs-sync` が候補ありを案内した時にユーザーが呼び出す。

## 重要な設計原則

- **配布資産の原則**: 本リポジトリを single source of truth とし、ツールキット資産は対象リポジトリ内に symlink する。ユーザー環境全体の components は `install_global.sh` で別途導入する。
- **L0（`docs/L0_concept/`）は 100% ユーザー管理**: AI が L0 に直接書き込むことはない。唯一の書き込み経路は `/concept-maker` によるユーザー承認付き追記であり、`/init-docs` は L0 が存在しない場合の初回作成のみを行う（既存 L0 は再実行時も変更しない）。
- ルーティング判定は単一質問: 「この変更で `docs/*` への追加・変更・削除が必要か？」
- 実装 issue は task フローで扱い、agenda issue は mtg フローで人間が実装範囲を決定する（patch フローには issue 不要）
- task フローのコミット形式: `<type>(#<issue number>): <short description>` (Conventional Commits)
- ワークスペースのクリーン化は stash で行う（破壊的操作禁止）
- git diff が事実。AI の要約・解釈は補助情報にとどめる
- **承認済みプランからの逸脱（Phase 1 の実装中のみ）**: 実装中に承認済みの方法・範囲・完了条件に従えない場合は、事後報告ではなく作業を止めて再承認を得る。Phase 2 以降の異常とリポジトリ外操作は再承認の対象ではなく、停止して報告する（`commands/task.md` の「Phase 2 以降・リポジトリ外操作の異常時」節）。規模・検証の難しさ・リスクは方法を黙って変える理由にならない。ユーザーが対話で選んだ内容はプランと issue に記録する。逸脱・未達は PR 本文と最終報告の先頭で、事実のとおりに報告する

## テンプレートの場所

- template の実体は toolkit の `components/templates/` に保持する
- Claude Code は `.claude/templates/*.md`、Codex CLI は `.codex/templates/*.md` の symlink 経由で参照する
- `templates/issue.md` → issue draft
- `templates/pr.md` → PR body
- `templates/readme.md` → 新規リポジトリの README.md 雛形

## リポジトリへの操作ルール（必須）

このリポジトリに影響する操作を行う際は、以下のルールに従うこと。

### ファイル編集・追加・削除の操作
**ファイルを編集・追加・削除する際は、必ず `/work` を実行すること。**
直接編集は禁止。`/work` 経由でルーティング判定・ブランチ作成・コミットを行う。

### 一時ファイルの作成
AI agent がテスト・検証・中間生成物などで一時ファイルを作成する必要がある場合は、原則として `/tmp/claude-code-kit/$SESSION_ID/` 配下を使用すること。

- `/tmp` 直下や任意の一時ディレクトリには作成しない
- セッション終了時に Stop hook が `/tmp/claude-code-kit/$SESSION_ID/` を削除する
- 永続化が必要な成果物は一時ディレクトリではなく、作業計画で明示したリポジトリ内の対象パスに作成する

### 安全性が実行時変数に依存する危険操作（resolve-then-embed）
`rm` のような危険操作の対象パスが、その場で解決される shell 変数に依存する場合（例: `rm -f "$SESSION_APPROVED"`）、変数参照のまま実行してはならない。`hooks/auto-approve-readonly.sh` はコマンドテキストを静的にしか判定できず、変数の実際の値を実行せずに検証する手段がないため、これは常に確認プロンプトへ落ちる。

代わりに次の2段階に分けること:
1. **解決ステップ**: 値を得るためだけの read-only コマンド（例: `echo "$SESSION_APPROVED"`）を実行する。
2. **実行ステップ**: 手順1の出力に現れた値を、変数ではなく**リテラル文字列として**次のコマンドに埋め込む（例: `rm -f "<手順1で得た絶対パス>"`）。

hook はリテラル引数が既知の安全なパス（現在セッションの session-approved ファイル自身、または working repo 内）に一致する場合のみ自動承認する。対象がどちらにも一致しない場合や、変数・グロブ・複数引数が残っている場合は通常の確認フローに落ちる（安全側フォールバック）。

根拠・詳細: issue #248, `hooks/auto-approve-readonly.sh` の `is_rm_f_on_safe_literal_path`

### 絞り込み読み（citation-based narrowed read）の検証
`docs/L3_implementation/specification_summary.md` のような大きい集約 doc を読む際は、全文 Read せず、まず対象の見出し（`^#+` 行や `### <コマンド名>` 等）を Grep で特定してから、該当行範囲のみ `offset`/`limit` で対象読みする。

L3 per-file doc の `根拠: <file>:<line-range>` citation を使った対象読みも含め、citation や見出し grep に基づく絞り込み読みは、対象読みした内容が期待する箇所（見出し・関数名・キーワード等、根拠として使った情報から特定できる目印）を実際に含んでいるかを確認してから信頼すること。

理由: 絞り込みの起点（citation の行番号、見出しの位置）は対象ファイルの変更により古くなり得る（stale citation）。offset/limit 読みは指定範囲に何らかの内容があれば成功するため、範囲がずれていても目に見えるエラーにならず、誤った箇所を正しい箇所だと思い込んだまま作業を進めてしまう。

含まれていなかった場合:
1. 対象ファイルを Glob/Grep で独自に再検索するか、全文 Read にフォールバックする
2. citation の起点となった doc（L3 per-file doc 等）の記述が古い可能性をユーザーに報告する

根拠・詳細: issue #363（`commands/work.md` の investigation phase で発見した stale citation の実例が発端）

### /work フロー対象外の操作（git 管理操作）
以下の操作は `/work` フローに乗らないが、実行前に必ず理由を説明しユーザーの明示的な確認を取ること:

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
