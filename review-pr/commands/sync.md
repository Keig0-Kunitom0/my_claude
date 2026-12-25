---
description: "/review-pr のレビュー結果を PR に反映する（pending レビューとして投稿し、解消済みのスレッドを resolve する）"
argument-hint: "<PR URL または PR番号/ブランチ名> [--file <レビュー結果ファイルの絶対パス>]"
allowed-tools: ["Bash", "Read", "Edit", "AskUserQuestion"]
---

# /review-pr:sync

`/review-pr:review-pr` が保存したレビュー結果ファイルの状態を、PR に反映する。

**引数**: `$ARGUMENTS`

| やること | やらないこと |
|---|---|
| 指摘を **pending のレビュー**として PR に投稿する | **レビューの submit**（承認・変更要求・コメントの確定）。必ず人間が行う |
| 再レビューで解消と判定された指摘のスレッドを resolve する | 指摘が正しいか・解消したかの**判定**。判定は `/review-pr:review-pr`（再レビューは `rereview-lead`）と、外部の検証の担当 |
| 反映した結果をレビュー結果ファイルに記録する | レビュー結果ファイルの既存の指摘の書き換え |

**このコマンドは判定をしない。** 投稿するか・resolve するかは、レビュー結果ファイルに書かれた状態だけで決める。
自分で差分を読んで指摘を足したり、指摘を取り下げたりしてはならない。

---

## Step 1: 対象の特定

1. 引数から PR を特定する（PR URL / PR番号 / ブランチ名。解釈は `/review-pr:review-pr` の Step 1 と同じ）。
   PR が無い場合は反映先が無いため、その旨を伝えて終了する。
2. PR の情報を取得する。

   ```bash
   gh pr view {N} --json url,number,headRefName,headRefOid,baseRefName
   ```

3. レビュー結果ファイルを決める。
   - `--file` で絶対パスが渡されたら、それを使う（別コマンドや起動プロンプトから渡される場合）
   - 渡されなければ `{git rev-parse --show-toplevel}/.claude/reviews/{サニタイズ済みブランチ名}.md` を使う
     （サニタイズの規則は `/review-pr:review-pr` の Step 2-1 と同じ）
   - ファイルが無ければ、先に `/review-pr:review-pr` を実行するよう伝えて終了する

## Step 2: 反映してよい状態かの確認

**レビュー結果ファイルのメタ情報 `レビュー済みコミット` と、PR の `headRefOid` が一致することを確認する。**
一致しなければ**何も投稿せずに中断**し、両方の SHA を報告する。レビューした後に PR へコミットが積まれていると、
指摘の行番号がずれたり、既に直っている問題を指摘したりするため。再度 `/review-pr:review-pr` を実行してから
やり直すよう伝える。

**自分の pending レビューが既に PR にあるかを確認する。** GitHub では1人が1つの PR に持てる pending レビューは1つまで。

```bash
gh api repos/{owner}/{repo}/pulls/{N}/reviews --jq '.[] | select(.state == "PENDING") | .id'
```

既にある場合は**新しく作らずに中断**し、GitHub 上で submit するか破棄してから再実行するよう伝える
（既存の pending レビューに勝手にコメントを足すと、人間が書きかけたものと混ざるため）。

## Step 3: 投稿する指摘の選別

レビュー結果ファイルを Read で読み、「指摘事項」セクション（P0〜P3）の各指摘を次の表で振り分ける。

| 指摘の状態 | 扱い |
|---|---|
| チェック済み（`- [x]`。既に解消） | 投稿しない（Step 5 の resolve の対象になりうる） |
| 「PR への反映」セクションに、投稿済みとして記録がある | 投稿しない（二重投稿を防ぐ） |
| `検証` 行が **採用** | **投稿する** |
| `検証` 行が **棄却** | 投稿しない（誤った指摘と判定されたため） |
| `検証` 行が **要人間確認** | 投稿せず、人間への報告に回す |
| `検証` 行が無い（外部の検証を通していない） | 下記 |

**`検証` 行が無い指摘の扱い**: 外部の検証を通さずに使う場合にあたる。該当する指摘があれば、件数と一覧を示したうえで
`AskUserQuestion` で「検証なしで投稿するか」を確認し、同意が得られた場合だけ投稿対象にする。黙って投稿しない。

**投稿の対象外**:

- 「別途対応推奨」セクション（今回の PR の変更範囲外のため）
- 「人間の目視が必要な箇所」セクション（レビューする人間向けの情報で、PR の作者への指摘ではないため）

## Step 4: pending レビューの作成

### 4-1. 行コメントにするか、本文に載せるかを決める

```bash
gh pr diff {N}
```

各指摘の `場所`（`file:line`）が、**差分の変更後の側（RIGHT）の hunk の範囲内**にあれば行コメントにする。
範囲外（差分に現れない行、場所がファイル単位のもの、画面や動作で見つかった問題など）は、レビューの**本文**に載せる。
GitHub は差分の外の行へのコメントを受け付けないため、無理に行コメントにしない。

### 4-2. コメントの書き方

1つの指摘を1つのコメントにする。レビュー結果ファイルの記述をそのまま使い、言い換えて内容を変えない。

```
**[P{優先度}] {タイトル}**

{根拠}

**修正案**: {修正案}
```

本文に載せる指摘は、同じ形式で「行に紐づかない指摘」の見出しの下に並べる。画面や動作で見つかった問題で、
レビュー結果ファイルに再現手順・期待結果・実際の結果・証跡が書かれていれば、それも載せる。

### 4-3. 作成

`event` を指定せずに作成すると pending レビューになる。**`event` を指定してはならない**（指定すると submit される）。

```bash
gh api repos/{owner}/{repo}/pulls/{N}/reviews \
  --method POST \
  --input <リクエスト本文の JSON ファイル>
```

リクエスト本文:

```json
{
  "commit_id": "{headRefOid}",
  "body": "{本文}",
  "comments": [
    { "path": "{ファイルパス}", "line": {行番号}, "side": "RIGHT", "body": "{コメント}" }
  ]
}
```

作成後、レビューの id と各コメントの id を取得する（Step 6 で記録するため）。

```bash
gh api repos/{owner}/{repo}/pulls/{N}/reviews/{review_id}/comments --jq '.[] | {id, path, line}'
```

投稿する指摘が1件も無ければ、pending レビューは作らない。

## Step 5: 解消済みスレッドの resolve

次の**すべて**を満たすスレッドだけを resolve する。

1. 「PR への反映」セクションに、このコマンドが投稿した記録（コメント id）がある
2. その指摘が、再レビューで**解消**と判定されてチェック済み（`- [x]`）になっている
3. そのコメントが既に submit されている（pending のままのコメントは resolve できない）
4. まだ resolve されていない

「部分解消」「未解消」「不適切」はチェックが付かないため、resolve されない。

スレッドの特定は、コメント id とスレッドの最初のコメントの id を突き合わせて行う。

```bash
gh api graphql -f query='
  query($owner:String!, $repo:String!, $number:Int!) {
    repository(owner:$owner, name:$repo) {
      pullRequest(number:$number) {
        reviewThreads(first:100) {
          nodes { id isResolved comments(first:1) { nodes { databaseId } } }
        }
      }
    }
  }' -F owner={owner} -F repo={repo} -F number={N}

gh api graphql -f query='
  mutation($id:ID!) { resolveReviewThread(input:{threadId:$id}) { thread { isResolved } } }
' -F id={スレッドの id}
```

**スレッドを一意に特定できない場合は resolve しない。** 人間が確認すべきものとして報告に回す。
他の人が書いたスレッドは対象にしない。

## Step 6: 反映結果の記録

レビュー結果ファイルの末尾に「PR への反映」セクションを作り（既にあれば更新し）、指摘ごとに1行で記録する。

```markdown
## PR への反映

> `/review-pr:sync` が管理するセクション。`/review-pr:review-pr` はこのセクションを変更しない。

| 指摘 | 対象コミット | 検証 | コメント id | 状態 |
|---|---|---|---|---|
| 3 | `{SHA の先頭7桁}` | 採用 | 123456789 | pending / 投稿済み / resolve 済み |
| 4 | `{SHA の先頭7桁}` | 要人間確認 | — | 未投稿（人間の確認待ち） |
| 5 | `{SHA の先頭7桁}` | 棄却 | — | 投稿しない |
```

- 同じ指摘の行が既にあれば、状態だけを更新する（行を増やさない）
- 「pending」だった行は、次回の実行時にコメントが submit 済みであれば「投稿済み」に更新する
- **既存の指摘の本文やチェックボックスは変更しない**（判定は `/review-pr:review-pr` の担当のため）

## Step 7: 報告

次をまとめて報告する。

- pending レビューに載せた指摘（行コメント N 件 / 本文 N 件）と、その PR の URL
- **submit は人間が行うこと**（GitHub の PR 画面で内容を確認して submit する）
- 投稿しなかった指摘と理由（棄却 / 要人間確認 / 検証なしで同意が得られなかった / 投稿済み）
- **要人間確認の指摘の一覧**（人間が判断して、必要なら自分でコメントする）
- resolve したスレッドと、特定できずに残したスレッド
- 中断した場合はその理由（SHA の不一致 / 既存の pending レビュー）

---

## 使用例

```
/review-pr:sync https://github.com/{owner}/{repo}/pull/1234
# カレントリポジトリの .claude/reviews/ にあるレビュー結果を PR に反映する

/review-pr:sync 1234 --file /path/to/repo/.claude/reviews/1234-add-retry-to-webhook.md
# レビュー結果ファイルを明示する（worktree の中から本体リポジトリのファイルを指定する場合など）
```

## 運用上の注意

**pending レビューの作成と resolve は、PR に対する外部操作である。** 自動化の範囲を段階的に広げる場合は、
Claude Code の permissions で `gh api` によるレビューの作成・GraphQL の mutation を承認制にしておき、
実績を見てから外すこと。
