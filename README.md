# template-skills

> **注記:** このテンプレートから作ったリポジトリでは、この見出しとリポジトリ名の記述を新しいリポジトリ名へ差し替える。

Fandhe-AI 組織のスキル集リポジトリ用テンプレート。`skills/<name>/SKILL.md` を実体とし、
[vercel-labs/skills](https://github.com/vercel-labs/skills) CLI（`npx skills add`）で
導入先リポジトリへ配布するスキル集を、このテンプレートから新設する。

リポジトリの詳細な構成・委譲方針・規約は [CLAUDE.md](CLAUDE.md) を参照（構成ツリーの正は
CLAUDE.md に一本化し、本 README には置かない）。

## このテンプレートの使い方

### 1. リポジトリを作成する

GitHub の「Use this template」ボタン、または gh CLI で作成する:

```bash
gh repo create <org>/<name> --template Fandhe-AI/template-skills --private
```

### 2. 作成後にやること

1. **sample-skill を置換する** — `skills/sample-skill/` を削除し、実スキルを追加する
   （`create-skill` スキルで scaffold・symlink・ドキュメント更新まで自動化できる）。
   SKILL.md は概要と参照索引にとどめ、詳細は `references/<主題>.md` へ分ける
   （サイズ予算は `.claude/rules/context-budget.md`・`docs/context-budget.md`）
2. **Overview を差し替える** — 本 README の見出し・冒頭説明と、`CLAUDE.md` の
   Overview / Current Skills の差替枠（`<このリポの概要を書く>` 等）を実内容へ更新する
3. **AGENTS.md の固有観点を書く** — 「リポジトリ固有の観点」章の差替枠を埋める
4. **setup-repo-guards を適用する** — 組織標準の CI ガード一式
   （ai-review / 必須チェック集約ジョブ / branch protection ruleset）を導入する
5. **main-red-notify の CI の ID を書き換える** — `.github/workflows/main-red-notify.yml` の
   `if` と `workflow-id` には、このテンプレートの CI の ID を固定で書いている。ID はリポジトリごとに
   異なり、書き換えないと通知が黙って動かない。既定ブランチに `ci.yml` が入った後に
   `gh api repos/<org>/<name>/actions/workflows/ci.yml --jq .id` で ID を読み、両方を書き換える
6. **軽量ランナーの指定を見直す** — `gha-light-public`（Fandhe-AI の public リポジトリ専用の軽量ランナー）と
   `gha-light`（private 用の軽量ランナー）を指定している job が対象。`.github/workflows/ai-review.yml` の
   `post-feedback-runner: gha-light-public` と `gate-runner: gha-light-public`、および `runs-on` に
   `${{ github.event.repository.private && 'gha-light' || 'gha-light-public' }}` を書いた job
   （`ci.yml` の `structure` と `main-red-notify.yml` の `notify`。規約は `.claude/rules/github-actions.md` の「runner 方針」）。ランナーグループの許可リストに入った public リポジトリと
   Fandhe-AI の org 内でしか使えないため、org の外に作った場合や、許可リストに入れる前の public リポジトリでは、
   ジョブがランナーを得られず待ち続ける。その場合は `ai-review.yml` の 2 行を消し、`runs-on` を `ubuntu-latest` へ戻す。
   private で作った場合も `ai-review.yml` の 2 行（public 専用の `gha-light-public` 固定）は必ず消す
   （ai-review のジョブがランナーを得られず待ち続ける。private では既定値が軽量ランナー `gha-light` に自動で切り替わる）。
   `runs-on` の式は private なら `gha-light` になるのでそのままでよい。
   public で軽量ランナーを使い続けるなら、PR の作成を `collaborators_only` にし、ランナーグループの許可リストへの追加を
   org の管理者に依頼する
7. **導入節のリポ名とスキル名を差し替える** — 本 README の「Claude Code・Codex・OpenCode・Hermes Agent・
   Gemini CLI・Muse Code での使い方」節にある `Fandhe-AI/<このリポ名>` と `<スキル名>` を、新しい
   リポジトリ名と実スキル名へ差し替え、注記（テンプレート）を消す。あわせて、6 ツール中立の静的検査
   （`.github/scripts/check-tool-neutral.sh --strict`）が `skills/` の全スキルで通ることを確かめる
   （ツール専用のスキルだけ `.github/tool-neutral-exclude.txt` で外せる。規約は `.claude/rules/tool-neutral-skills.md`）

## Claude Code・Codex・OpenCode・Hermes Agent・Gemini CLI・Muse Code での使い方

> **注記（テンプレート）:** この節のリポジトリ名（`Fandhe-AI/<このリポ名>`）とスキル名（`<スキル名>`）は、
> このテンプレートから作ったリポジトリで実際の名前へ差し替える（「作成後にやること」の 7）。

スキルは 6 ツール（Claude Code・Codex・OpenCode・Hermes Agent・Gemini CLI・Muse Code）のどれで読んでも同じ手順で動くように書く（規約は [tool-neutral-skills.md](./.claude/rules/tool-neutral-skills.md)、静的検査は `.github/scripts/check-tool-neutral.sh --strict` で CI の Skill structure check が実行する）。違うのは配置場所・起動の仕方・引数の渡し方・承認の書き方だけである。ただし同梱スクリプトを使うスキルは、読み込んだ SKILL.md があるディレクトリ（SKILL.md ファイル自体ではなくその親ディレクトリ）の絶対パス（`SKILL_DIR`）を、ツールが読み込んだスキルに紐付けて提示する情報から取得できることが前提になる。Codex は取得できる。Claude Code はプロジェクト領域では起動結果のベースディレクトリで確かめた。ユーザー領域（`-g`）は実機で未確認で、場所を確かめられない場合は同梱スクリプトを使う Step の前で止まる。OpenCode・Hermes Agent・Gemini CLI・Muse Code は取得元が未検証のため、絶対パスが出ていれば使い、出ていなければ推測せず、同梱スクリプトを実行する Step の前で停止して報告する。

| 項目 | Claude Code | Codex | OpenCode |
|------|-------------|-------|----------|
| 配置場所 | `.claude/skills` | `.agents/skills` | `.opencode/skills`・`.claude/skills`・`.agents/skills`（同名は `.agents` が勝つ） |
| `npx skills add` の指定 | `-a claude-code` | `-a codex` | `-a codex`（`.agents/skills` に置かれる） |
| 起動 | `/<スキル名>` | `$<スキル名>`（説明に合う依頼なら暗黙にも起動） | 依頼文に `@<スキル名>`、または説明に合う依頼での自動選択 |
| 非対話実行 | `claude -p` | `codex exec` | `opencode run` |

Codex・OpenCode へは `npx skills add Fandhe-AI/<このリポ名> --skill <スキル名> -a codex -y` のように指定する（`.agents/skills` に置かれ、`.claude/skills` には触れない）。Claude Code へは `-a claude-code` を指定する。

### 引数

引数は置換されず、起動時の文字列としてそのまま渡る（Codex・OpenCode で実機確認済み。Claude Code では `$ARGUMENTS` を持たないスキルに `ARGUMENTS: <値>` が追記される）。スキルは「起動時に渡された文字列を引数とする」と読み、無ければ確認する。

```text
/<スキル名> 123          # Claude Code
$<スキル名> 123          # Codex
@<スキル名> 123          # OpenCode（依頼文の中に書く）
```

### 起動時の承認の書き方

- 確認を省きたいときは、起動時の指示に「確認なしでコミットまで進めてよい」「この計画で実装してよい」のように書く。書かずに非対話で実行すると、スキルは書き込み前の確認で止まり、確認事項を報告して終わる。
- 起動を頼むこと自体（「コミットして」「Issue を実装して」）は承認にならない。
- 安全上の確認（秘密情報の検出、削除・公開範囲・保護設定の変更のような元に戻せない操作）は、起動時の指示では省けない。Codex は本文の文言だけでは守りきれないことがあり、`.codex/rules` の `prefix_rule`（`decision = "prompt"`）で実行側でも止められる（規約の「ユーザーへの確認と承認」節）。

### Hermes Agent・Gemini CLI・Muse Code での使い方

`-a codex` で `.agents/skills` に入れれば、Codex・OpenCode に加えて Gemini CLI・Hermes Agent・Muse Code も同じ場所から読む。専用のセットアップスキル（init / update 系）は Hermes Agent・Gemini CLI・Muse Code 用には作らない。

```bash
# 1 回で Codex・OpenCode・Gemini CLI・Hermes Agent・Muse Code に入れる（project の .agents/skills）
npx skills add Fandhe-AI/<このリポ名> --skill <スキル名> -a codex -y
```

| ツール | 導入後に必要なこと | 根拠 |
|--------|--------------------|------|
| Gemini CLI | フォルダを trust する（未 trust だと project のスキルは 0 件）。AGENTS.md を読ませるなら設定の `context.fileName` に `["AGENTS.md","GEMINI.md"]` を置く。`gemini skills list` で確認する | trust と一覧は実測（0.41.2）。`context.fileName` は docs |
| Hermes Agent | `hermes skills trust` を実行する（実行前は 0 件）。`-a hermes-agent`（`.hermes/skills`）と併用しない。同名が両方にあると警告なしで両方とも一覧から消える | 実測（v1.0.3） |
| Muse Code | project のスキルは workspace を trust したときだけ読まれる。skills CLI に agent ID が無いので `-a codex` で入れる。`.claude/skills` も走査するため同名を両方に置くと重複し得る。`muse skills list` で確認する | docs のみ（未導入・未実測） |

- global に入れるとき、`-a codex -g` の `~/.agents/skills` は Codex・Gemini CLI・Muse Code が読む（出典は skills CLI と各ツールの docs で、実測ではない）。Hermes Agent は `-a hermes-agent -g`（`~/.hermes/skills`）で入れる。
- 引数は Hermes Agent・Gemini CLI・Muse Code とも `$ARGUMENTS` 置換に頼れない。起動時の依頼文として渡す（Gemini・Muse は docs に引数置換の記述が無く、いずれも未実測）。
- 指示ファイルは Hermes が `.hermes.md` > `AGENTS.override.md` > `AGENTS.md` > `CLAUDE.md`、Gemini が `GEMINI.md`、Muse が `AGENTS.md` / `CLAUDE.md` 等（いずれも docs）。
- 非対話での実行例は実測していないので載せない。スキルの起動の書き方・承認・sandbox の挙動も Hermes Agent・Gemini CLI・Muse Code では未確認である。規約と実測・docs の区別は [tool-neutral-skills.md](./.claude/rules/tool-neutral-skills.md) を参照。
- Codex の既定 sandbox は `.git`・`.agents`・`.codex` を読み取り専用にする。`codex exec` では昇格の要求が出ないため、`.git` に書くスキルは `.git` を書き込み可にした permissions で実行するか、ユーザーが自分で実行する。

## スキル一覧

| スキル | 説明 |
|--------|------|
| sample-skill | テンプレート同梱のサンプルスキル。新スキル作成時の雛形（利用時に置換する） |

## 関連リポジトリ

| リポジトリ | 内容 |
|-----------|------|
| [Fandhe-AI/agent-cli-skills](https://github.com/Fandhe-AI/agent-cli-skills) | CLI 開発ワークフロースキル集（コミット・PR・Issue・レビュー等） |
| [Fandhe-AI/agent-reference-skills](https://github.com/Fandhe-AI/agent-reference-skills) | 参照スキル集（github-docs・anthropic-claude-code 等） |
| [Fandhe-AI/agent-util-skills](https://github.com/Fandhe-AI/agent-util-skills) | ユーティリティスキル集（create-html-report・setup-firebase-hosting 等） |
