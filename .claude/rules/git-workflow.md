# Gitワークフロー

## コミット

- Conventional Commitsに従う: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`
- メッセージは変更の目的（why）を1〜2文で簡潔に記述する。
- 1コミット = 1つの論理的な変更。大きな変更は意味のある単位で分割する。

## ブランチ

- `feat/xxx`, `fix/xxx`, `refactor/xxx` の命名規則に従う。
- main/masterへの直接pushは避ける。

## プルリクエスト

- プロジェクトの採用ブランチ戦略を把握し、適切なベースブランチを決定する。
- タイトルはConventional Commitsを厳密に守る（タイプ、スコープ、破壊的変更`!`の明示）。70文字以内。
- 本文の構成:
  - **Why**: 変更の動機を短く記述する。
  - **What**: 書く場合は具体的に、第三者が読んでわかる言葉遣いを心がける。
  - **How**: 実装上の特記事項がある場合のみ記述する。
- 関連するissueがあればリンクする。

## PRの変化を待つ

- github.comのPRのレビュー、コメント、CI完了、マージなどを待つときは、`sleep`や定期実行でのポーリング、`gh pr checks --watch`、`gh run watch`より`gh event listen`を優先する。
- Bashの`run_in_background`で起動し、終了通知を受けて続きを進める。既定では最初の1件で終了する。必ず`--timeout`を付ける（時間切れは終了コード8）。

```sh
gh event listen --resource https://github.com/OWNER/REPO/pull/NUMBER \
  --event com.github.pull_request.review.submitted.v1,com.github.pull_request.check_suite.status.changed.v1 \
  --timeout 30m
```

- `--event`に指定できる種類（前に`com.github.pull_request.`が付く）:
  - `review.submitted.v1`: レビューの提出
  - `comment.created.v1`: PRへのコメント（レビューコメントは含まない）
  - `check_suite.status.changed.v1`: check suiteの完了
  - `state.changed.v1`: マージ、クローズ、再オープン、Draftの切り替え
  - `head.changed.v1`: headブランチの更新
  - `merge_conflict.v1`: コンフリクトの発生
- 接続前と切断中のイベントは届かない。stderrに`Listening for events.`が出た後にPRの現在の状態を読み、すでに条件を満たしていないか確かめる。
- イベントは変化の合図として扱い、内容は`data.api_url`や`gh pr view`で読む。同じイベントが重複して届くことがある。
- check suiteは1件ごとに通知される。CI全体の完了は、通知のたびに`gh pr checks`で判断し、残っていれば待ち直す。
- コマンドがない（gh 2.105.0未満）、またはプレビューが無効で使えない場合は、`gh pr checks --watch`などの従来の方法で待つ。PRに紐づかない実行やGitHub Enterpriseも対象外。

## コミット前チェック

- シークレット（APIキー、トークン等）が含まれていないことを確認する。
- `.env`, `credentials.json` 等のファイルをコミットしない。
