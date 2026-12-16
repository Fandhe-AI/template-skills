# context 予算の根拠と雛形

`.claude/rules/context-budget.md`（常時ロードされる要点）の詳細。守る手段は規約と PR レビューで、CI チェックは足さない。

## なぜ予算が要るか

スキルを起動すると SKILL.md が、セッションを始めると CLAUDE.md・`paths:` の無い rules・MEMORY.md が全文 context へ入る。読まれる量は書いた量に比例し、手順に不要な経緯・実測記録・判定表は毎回の token になる。スキルが育った先行リポジトリでは SKILL.md が 200 KB 超、CLAUDE.md が 36 KB、`paths:` 無しの rules が合計 60 KB 超まで肥大した。後から削るより、最初から予算内で書くほうが安い。

パスに紐づかない行動規範（コミット・セキュリティ・委譲・検証など）に `paths:` を付けない理由: 必要な場面で読まれなくなる。

単一の巨大ファイル（`DETAIL.md` など）へまとめない理由: 全文を読まれて削減にならない。

| 対象 | 予算 |
|------|------|
| SKILL.md | 上限 30 KB・目標 20 KB・500 行以下 |
| references 1 ファイル | 30 KB 以内（主題別） |
| CLAUDE.md | 20 KB 以下 |
| `paths:` 無しの rules | 1 本 5 KB 以下・合計 30 KB 以下 |
| MEMORY.md | 合計 12 KB 以下・1 行 150 字以内 |

テンプレート同梱の `paths:` 無しの rules は、1 本 5 KB 以下・合計 30 KB 以下に収めてある。超過が出たら、そのファイルを触る PR で、`paths:` を付ける・節を `docs/` や references へ移す・要約にする、のいずれかで予算へ寄せる。

## sample-skill を置き換えるときに守ること

このテンプレートの `skills/sample-skill/` は予算内の小さな雛形（約 4 KB）である。実スキルへ置き換えるとき、最初から次を守る。

- 新しい SKILL.md は sample-skill と同程度の「概要＋手順の骨格」で書き始める。詳細が増えたら SKILL.md へ足さず `references/<主題>.md` を作る。
- `create-skill` で scaffold した場合も、生成された SKILL.md が予算内かを `wc -c skills/<name>/SKILL.md` で確かめる。
- `CLAUDE.md` の Overview・Current Skills の差替枠は要約で埋める。スキルごとの詳細は SKILL.md か `docs/` に置き、CLAUDE.md へ転記しない。スキルが増えてツリーが肥大したら、詳細を `docs/repo-structure-details.md` へ移し、CLAUDE.md のツリーは 1 項目 1〜2 行の要約に保つ。
- 新しい rule を足すときは、特定パスの作業でしか要らないなら `paths:` を付ける。`paths:` 無しで足すなら 5 KB 以下にし、合計 30 KB を超えないか確かめる。
- ルールの追加・編集のたびに、`wc -c CLAUDE.md .claude/rules/*.md` で予算内かを確かめる。

## 書き方

### 何をどこへ書くか

| 内容 | 置き場所 |
|------|----------|
| 目的・使いどころ・手順の骨格・止める条件・承認境界 | SKILL.md |
| 手順の詳細・判定表・コード例・長い契約 | `references/<主題>.md` |
| 経緯・Issue/PR 番号つきの「なぜそうなったか」 | コミット・PR 本文（必要なら `docs/`） |
| 実測記録・測定日つきの表 | `docs/` か references（SKILL.md・CLAUDE.md には書かない） |
| ディレクトリ構成の詳細 | `docs/repo-structure-details.md`（CLAUDE.md のツリーは要約） |

### SKILL.md の構成（概要＋参照索引）

SKILL.md は読む順に迷わせない薄い入口にする。詳細を読むかどうかは、索引の 1 行を見て決められるようにする。

1. 概要: 目的・使いどころ・入出力。
2. 手順の骨格: Step ごとに 1〜数行。止める条件（中止・エスカレーション）と承認境界（ユーザー承認が要る操作）は骨格に残す。詳細が要る Step では索引の項目を指す。
3. 索引: 末尾か該当 Step に、場面と読む references を 1 行ずつ並べる。

骨格の例:

```markdown
# <skill-name>

<目的と使いどころを 2〜3 行>

## 手順
1. Step 1 <要点>（承認前に実装しない）
2. Step 2 <要点>。判定が割れたら止めて報告する（詳細は索引の「判定表」）

## 参照索引

| 場面 | 読むファイル |
|------|-------------|
| 引数の意味・既定値を確認するとき | `references/args.md` |
| 失敗した run から復旧するとき | `references/recovery.md` |
```

- 索引は SKILL.md の索引節か `references/README.md` のどちらかに置く。ファイル名は主題が分かる名前にする（`args.md`・`recovery.md` など）。
- references は主題ごとに 1 ファイル 30 KB 以内。`DETAIL.md` のような単一の巨大ファイルへ集約しない。全文を読まれると削減の意味が無くなる。
- どうしても 30 KB を超える reference は、冒頭に「全文を読まない・見出しを grep して該当節だけ offset/limit で読む」と書く。
- 同梱スクリプトを実行する手順は、`SKILL_DIR` から実行する規約（`.claude/rules/tool-neutral-skills.md`）に従う。スクリプトの契約の詳細は、スクリプト冒頭の要約と references に置く。

## 作業時の習慣

- 巨大ファイルは全文 Read せず、`grep -n '^#' <file>` で見出しを出し、`offset`/`limit` で必要な節だけ読む。
- 同じファイルを繰り返し読まない。必要な箇所は 1 回で読み切り、要点を計画に写す。
- 調査は subagent に委譲し、要約だけ受け取る。subagent の報告は要点のみで、ログ全文を貼らない。
- 検証では出力全体と終了コードを確認する。大きい出力・テストログ・`gh`・`git log` は、`mktemp` で作ったリポジトリの外の一時ファイルに受け（`mktemp` が使えない環境では、リポジトリ外のディレクトリを明示して作る）、使い終えたら、自分が作ったファイルだけを `rm` で消す（`rm -rf` は使わない）。絞るのは呼び出し元への報告だけ。
- 移設先を作るときは節ごとにファイルを分ける（巨大な移設先は元のファイルと同じ問題を再生産する）。
