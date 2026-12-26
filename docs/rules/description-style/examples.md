# description の良い例 / 悪い例

`.claude/rules/description-style.md` から原文のまま移したもの。

## 良い例 / 悪い例

```yaml
# 悪い例 — 文章調で冗長、トリガー語なし、語の密度が低い
description: >
  このスキルはコミットメッセージを Conventional Commits 形式で
  作成するためのものです。

# 良い例 — トリガー語含む、略語 CC 含む、名詞列挙、密度が高い
description: >
  Conventional Commits (CC) 形式でコミットを作成。「コミットして」「変更をまとめて」で使用。
  type 自動選定（feat / fix / docs / chore 等）、co-author 付与、--no-verify 禁止。
```

```yaml
# 悪い例 — 関連スキルへの導線がなく、略語もない
description: >
  GitHub に別リポジトリとして公開されているスキルを
  このリポジトリに取り込むためのスキルです。

# 良い例 — 導線あり、別名・略語含む
description: >
  上流リポジトリ（vercel-labs/skills）への貢献スキル。「contribute-skill して」「OSSに貢献したい」で使用。
  fork / PR 作成・upstream sync を自動化。sync-skills-lock も参照。
```
