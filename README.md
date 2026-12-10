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
   （`create-skill` スキルで scaffold・symlink・ドキュメント更新まで自動化できる）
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
