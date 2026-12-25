---
description: "PR のコードレビューを別 worktree の新しいセッションに委譲する"
argument-hint: "<PR番号 / PR URL / ブランチ名>"
allowed-tools: ["Bash", "Read", "Skill", "AskUserQuestion"]
---

# /wt:review

`/review-pr:review-pr` を、PR の最新の head を固定した別 worktree の新しいセッションで開始する。
起動したら以降は人間がそのセッションを直接見る。

**引数**: `$ARGUMENTS`

---

## 引数の解釈（最初に行う）

| 渡された形 | 解決 |
|---|---|
| PR 番号のみ（`1234`） | そのまま使う |
| PR URL（`https://github.com/{owner}/{repo}/pull/1234`） | **末尾の数値**を PR 番号とする |
| ブランチ名（`1234/add-retry-to-webhook`） | PR 検出を省き、そのまま head ブランチとして使う |

```
/wt:review 1234
/wt:review https://github.com/foo/bar/pull/1234
/wt:review 1234/add-retry-to-webhook
```

URL または番号の場合は `gh pr view <PR番号> --json headRefName,headRefOid,number,title` で
head ブランチ名と **head の SHA** を取る。ブランチ名の場合は
`gh pr list --head <ブランチ名> --json number,headRefOid --limit 1` で PR を逆引きする。
PR が見つからない場合は `AskUserQuestion` で確認する
（**勝手にデフォルトブランチへ倒さない** — レビュー対象が変わってしまう）。

**URL をそのまま `NAME` に使ってはならない。** `NAME` はブランチ名から作る（下記）。

## 手順は共通スキルにある

`wt-dispatch` スキルを読んで、その手順0〜6に従うこと。
**ここに手順を書き写してはならない。**

このコマンドが持つのは下表の4項目だけ。

| 変数 | 値 |
|---|---|
| `NAME` | `review-<サニタイズ済みブランチ名>`（32文字以内に切り詰める） |
| `BASE_REF` | **PR の head の SHA**（下記「レビュー対象の SHA を固定する」で取得したもの） |
| `CHECKOUT_MODE` | **`detached`** |
| `BOOT_PROMPT` | 下記 |

## レビュー対象の SHA を固定する

`/wt:issue` と `/wt:run` はカレント HEAD が既定だが、**このコマンドだけは PR の最新の head の SHA に固定する**。

**なぜ**: レビュー対象は PR によって一意に決まる。呼び出し元がどのブランチにいるかは関係ない。
また、ローカルの `origin/<ブランチ>` は最後に取得した時点のキャッシュであり、古いままだと
古いコミットをレビューしてしまう。

`gh` で得た head の SHA を、その SHA だけ取得してから使う。

```bash
git fetch origin <headRefOid>
git cat-file -e <headRefOid>^{commit}   # 取得できたことを確認する
```

**`wt-dispatch` は `git fetch` しない方針だが、このコマンドだけは例外として取得する。** レビュー対象を
正しく固定することが、承認プロンプトが1つ増えることより重要なため。サンドボックスの中では認証で
失敗することがある（Claude Code の `sandbox.excludedCommands` に `git fetch *` を足すと通る）。
**取得に失敗した場合は、古い SHA で続行せずに中断する。**

## detached にする理由

レビュー対象のブランチに呼び出し元が既にいると、**同じブランチを2箇所に checkout できず
worktree 作成が必ず失敗する**。レビューは読むだけなので、ブランチ名が無くても実害がない。

## `NAME` のサニタイズ

ブランチ名は `/` を含むのでそのままでは使えない。`wt-dispatch` の名前制約を満たすこと。

1. `/` を `-` に置換する
2. 小文字英数・`-`・`_` 以外を `-` に置換する
3. **32文字以内に切り詰める。** `review-` が7文字を消費するので、ブランチ名から使えるのは
   **25文字まで**。切り詰めは単語境界で行う
4. 先頭が小文字英字であることを確認する

```
1234/refactor-notification-delivery-pipeline
  → review-1234-refactor        （20文字。OK）

review-1234-refactor-notification   （33文字。invalid_agent_name で失敗する）
```

ブランチ名の先頭に issue 番号が付く規約のリポジトリでは、切り詰めても先頭の番号で
一意性が保たれる。**worktree を作る前に長さを確認すること。**

## 同じ worktree が既にある場合（再レビュー）

同じ PR を2回目以降にレビューするとき、前回の worktree（`<repo_root>-wt/<NAME>`）が残っていることがある。
`wt-dispatch` の手順1（既存の worktree の確認）より前に、次を行う。

1. 既存の worktree が **detached HEAD** で、**未コミットの変更が無い**ことを確認する
   （`git -C "$WORKTREE" status --porcelain` が空）。満たさなければ、`wt-dispatch` の手順1に従って人間に選ばせる
2. 上で固定した SHA に切り替える。ブランチは動かさない

   ```bash
   git -C "$WORKTREE" checkout --detach <headRefOid>
   ```

3. その worktree で動いているセッションを探す（`herdr agent list` の `cwd` が `$WORKTREE` 配下のもの）
   - 見つかり、`agent_status` が `idle` なら、そのセッション（`pane_id`）に `BOOT_PROMPT` を投入する
     （`herdr agent prompt <pane_id> "<BOOT_PROMPT>"`）
   - 作業中（`working`）なら投入せず、人間に伝える
   - 見つからなければ、`wt-dispatch` の手順1に従って人間に選ばせる（撤収して作り直すなど）

**新しく作り直さずに既存のものを使う理由**: レビュー結果ファイルは本体リポジトリに保存されているため
増分レビューはどの worktree からでも続けられるが、セッションが残っていればその文脈も活かせる。
また、同じ PR の worktree が増え続けるのを防ぐ。

## `BOOT_PROMPT`

`<REPO_ROOT>` は `git rev-parse --show-toplevel` を**評価した実際の絶対パスに展開してから**渡す。

```
/review-pr:review-pr <PR番号>

レビュー結果の格納先は <REPO_ROOT>/.claude/reviews/ とする。
読み書き・既存レビューの探索とも、このパスを使うこと。
カレントディレクトリ配下ではなく、本体リポジトリの絶対パスであることに注意。

レビュー対象のコミットは <headRefOid> とする。HEAD がこの SHA と一致することを確認してから始めること。
```

`<headRefOid>` は上で固定した SHA の40桁。

**コマンド名は `/review-pr:review-pr` と完全修飾で書く。**
プラグインコマンドは `plugin:command` で名前空間が付くため、修飾なしで解決される保証がない。

`/review-pr` は2回目以降に前回レビュー時点からの増分だけを見る設計なので、
**探索先の固定は書き込み先の固定と同じくらい重要**（worktree 内を探すと毎回「初回」になる）。

## 実行

1. `wt-dispatch` スキルを読む
2. 上表の値を当てて手順0〜6を実行する
3. 手順6の内容を報告する（`workspace_id` を必ず含める）
