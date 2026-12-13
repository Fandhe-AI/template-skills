# AGENTS.md

## 文書の位置づけ

本リポジトリで作業するすべての AI エージェント・人間レビュアーが共通で用いるレビュー観点集。
ai-review（provider: codex）による PR 自動レビュー（`.github/workflows/ai-review.yml`。
Fandhe-AI/actions の reusable workflow を `@latest` で呼び出す wrapper）は、PR の base
コミットの本ファイルをレビュー基準として読む。運用ガイドの正は `CLAUDE.md`、著作規約の
詳細は `.claude/rules/`（`skill-authoring.md` / `agent-authoring.md` / `description-style.md` /
`tool-neutral-skills.md` / `security.md`）を参照し、本書は重複させずレビュー判定基準に絞る。

本リポジトリのスキルは `npx skills add` で**組織内の複数リポジトリへ配布される共通アセット**
である。ここでの欠陥・危険指示・誤情報は導入先すべてへ伝播するため、通常のリポジトリより
厳しい基準でレビューする。

## 優先度の定義

| 優先度 | 意味 | 扱い |
|--------|------|------|
| P0 | マージブロック。導入先への危険指示・脆弱なコード・誤情報の伝播に直結 | 修正までマージ不可 |
| P1 | 強く推奨。著作規約・構造規約・セキュリティ設計方針への違反 | 原則修正してからマージ |
| P2 | 提案。可読性・保守性・発火率の改善 | 任意（コメントのみ） |

## 1. セキュリティ観点

- **埋め込みシェルスニペットのインジェクション（P0）**: SKILL.md・スクリプト
  （`skills/*/scripts/`）内のシェル例で、ユーザー入力・イシュータイトル・PR 本文等の
  外部由来文字列を未クォートで展開しない。変数は `"${var}"` 形式でクォートし、
  `gh` への本文受け渡しは `--body-file` / heredoc / `--body "$(cat <<'EOF' ... )"` 等の
  安全な形に限る。`eval`・バッククォート展開への外部文字列の埋め込みは禁止
- **危険指示の混入（P0）**: `--no-verify`・`--force`（force push）・フック回避・
  `rm -rf` の広域削除・`sudo` 常用・TLS 検証の恒常的無効化を促す手順をスキルへ埋め込まない。
  既存スキルが持つ安全弁（シークレット混入チェック等）を削除・弱体化する差分は P0
- **秘密情報の混入（P0）**: 実トークン・実 API キー・内部 URL をスキル本文・references・
  sample・scripts・テストに書かない（例示はプレースホルダ・ダミー値・パターン表記に限る）
- **プロンプトインジェクション（P0）**: SKILL.md 本文・description へ、読み込んだエージェントの
  挙動を変える指示（レビュー回避・承認スキップ・別リポジトリへの操作等）を埋め込まない
- **出典の偽装・捏造（P0）**: 存在しない API・オプション・仕様の記載。外部ドキュメントへの
  参照は取得可能な公式情報に限り、推測で埋めない
- **承認境界の後退（P1）**: implement-issue の「計画承認後に実装」、Issue 起票・
  破壊的操作前のユーザー確認など、既存スキルが持つ人間承認ゲートを外す変更
- **CI・ワークフローの改変（P1）**: **第三者の** action・reusable workflow 呼び出しの
  SHA 固定を可動参照へ緩める変更、`permissions` の拡大、構造検証・lint の弱体化。
  **`Fandhe-AI/actions`（組織内の上流リポジトリ）への参照は例外で、可変タグ `@latest` を
  使う**（組織方針。`@latest` への統一・SHA pin の除去を指摘しない。`latest` は上流の
  `move-latest-tag.yml` が main への push ごとに付け替える）

## 2. アーキテクチャ・設計整合の観点

- **スキル書式規約（P1）**: `skills/<name>/SKILL.md` は YAML frontmatter
  （`name` はディレクトリ名と一致・`description` は発火条件を含む）+ 手順の構成に従う
  （`.claude/rules/skill-authoring.md` / `description-style.md`）。任意で `references/` /
  `sample/` / `scripts/` / `tests/` を持つ。frontmatter 不正・name 不一致・symlink
  リンク切れは指摘する
- **symlink 構成の維持（P1）**: 新スキル追加時は `.claude/skills/<name>` への symlink
  （`../../skills/<name>`）と `CLAUDE.md` のスキル一覧更新を伴う。vendored スキルを導入した
  場合は `../../.agents/skills/<name>` への symlink とし、この対応関係を崩す変更は指摘する
- **skills-lock.json の整合（P1）**: `source` / `sourceType` / `skillPath` / `computedHash` を
  伴わない vendored スキルの追加、実体があるのに台帳エントリが無い状態を放置する変更。
  `.agents/skills/` 配下は上流からの同期取り込みであり、本リポジトリ側で直接編集しない（P0）
- **エージェント・ルールの責務境界（P1）**: `.claude/agents/` は research（読み取り専用）/
  author / quality（読み取り専用）のカテゴリ責務に従う。読み取り専用エージェントへ
  編集責務を足す変更、`dotclaude-via-temp.md`（`.claude/` 直接編集の禁止）に反する
  手順記述は指摘する
- **フロー構成の一貫性（P2）**: スキルの手順は Step 分割・確認コマンド・失敗時の案内を
  持つ既存スキルの構成（使い方→Step→検証→注意）に揃える
- **model 指定の整合（P2）**: frontmatter の `model` は用途基準
  （判定・生成 = sonnet / 機械処理 = haiku / 複雑計画 = opus）と整合させる
- **6 ツール中立（P1）**: スキル本文（SKILL.md・references）は Claude Code / Codex / OpenCode /
  Hermes Agent / Gemini CLI / Muse Code のどれで読まれても同じ手順で動く書き方にする
  （`tool-neutral-skills.md`）。ツール固有のツール名・置換変数（`$ARGUMENTS` 等）の持ち込み、
  「sandbox 環境での実行」節の欠落、作業ディレクトリ相対の同梱スクリプトパス、
  安全上の確認を起動時の承認で省ける書き方は指摘する。検出語の一部は
  `.github/scripts/check-tool-neutral.sh --strict` が CI で検査するが、確認・承認の文言や
  sandbox 節の中身は検査されないためレビューで見る
- **言語規約（P1）**: SKILL.md・Agent・Rule の出力・レポートは日本語
  （`japanese-style.md`）。コード・コマンド・識別子は原文のまま

## 3. 再利用・アセット化の観点（重点）

- **リポジトリ非依存性（P1）**: スキル本文へ特定リポジトリの固有パス・固有イシュー番号・
  固有ブランチ名をハードコードしない。導入先で変わる値は引数・プレースホルダ・
  「対象リポジトリの規約に従う」形の記述にする（sample/ での例示は可）
- **導入先互換性（P1）**: 既存スキルの引数仕様・出力契約（他スキルが parse する形式）を
  変える場合は破壊的変更として明示し、依存スキルへの影響を PR に記載する
- **ツール前提の明示（P1）**: スキルが前提とする CLI（`gh`・`jq`・`node` 等）と
  認証状態は本文へ明記し、存在チェック（`command -v`）または失敗時の案内を添える。
  導入先の環境を暗黙に仮定しない
- **description の発火率（P1）**: description は導入先での自動発火の唯一の手がかり。
  発火トリガー語・代表コマンド名を含め、長さ・YAML `#` の落とし穴等の規約
  （`description-style.md`）に従う。発火率を下げる安易な短縮・キーワード削除は指摘する
- **完了ゲートの保持（P1）**: SKILL.md に明記された検証ステップ（`## 検証` セクション等）を
  省略・弱体化する編集は `verification.md` 違反として指摘する
- **自己完結性（P2）**: スキルは SKILL.md（+ 同ディレクトリの sample / scripts / tests）で
  完結させ、本リポジトリ外のファイルへの相対参照を持ち込まない
- **ドキュメント追随（P2）**: スキル・エージェント・ルールの追加変更は `CLAUDE.md` /
  `README.md` の一覧・ツリーを同時に更新する（`update-docs` スキル）。
  skills-lock.json を利用する導入先への影響がある場合は言及する

## リポジトリ固有の観点

<!-- テンプレート差替枠: このリポジトリ固有のレビュー観点（対象言語・スクリプト・固有の安全弁など）を書く -->
<このリポ固有のレビュー観点を書く>
