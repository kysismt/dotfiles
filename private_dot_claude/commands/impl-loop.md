---
allowed-tools: Bash(gh *), Bash(git *), Bash(claude *), Bash(cat *), Bash(mktemp *), Bash(rm *), Edit, Write, Read, Grep, Glob
description: 実装→PR作成→レビュー→修正を自走するループ
---

ユーザーの指示に従って実装し、PR作成、セルフレビュー、修正を自走で繰り返す。

## ユーザーの指示
$ARGUMENTS

## 全体フロー

### Step 1: 実装
ユーザーの指示（spec/プラン/自然言語）に従ってコードを実装する。
- CLAUDE.md や .claude/rules/ のルールに従うこと
- 新しいブランチを作成してコミットする

### Step 2: PR作成
`gh pr create` でPRを作成する。
- タイトルは変更内容を簡潔に表現
- descriptionには変更の概要を記載

### Step 3-5: レビュー→修正ループ (最大3回)

以下を最大3イテレーション繰り返す:

#### Step 3: レビュー (別セッション)

`~/.claude/commands/review-prompt.md` の内容を読み取り、PR番号とリポジトリ情報を埋め込んだプロンプトを作成して `claude -p` で実行する。

```bash
# リポジトリ情報取得
OWNER=$(gh repo view --json owner -q '.owner.login')
REPO=$(gh repo view --json name -q '.name')
PR_NUMBER=<作成したPR番号>

# review-prompt.md を読んでプロンプトを構築
REVIEW_PROMPT=$(cat ~/.claude/commands/review-prompt.md)

# 別セッションでレビュー実行
claude -p --allowedTools "Bash(gh *) Bash(git diff *) Bash(git log *) Bash(git show *) Read Grep Glob" \
  "以下のレビュー手順に従って PR #${PR_NUMBER} をレビューしてください。
リポジトリ: ${OWNER}/${REPO}

${REVIEW_PROMPT}"
```

#### Step 4: 新規指摘の確認

GraphQLで未resolveスレッド数を確認する:

```bash
gh api graphql -f query='
  query {
    repository(owner: "OWNER", name: "REPO") {
      pullRequest(number: PR_NUMBER) {
        reviewThreads(first: 100) {
          nodes {
            isResolved
          }
        }
      }
    }
  }
' --jq '[.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved == false)] | length'
```

- 未resolveスレッドが0件 → ループ終了、Step 6へ
- 1件以上 → Step 5へ

#### Step 5: 修正 (メインセッション)

PRの未resolveレビューコメントを読んで修正する。

1. GraphQLで未resolveスレッドとコメント内容を取得:
```bash
gh api graphql -f query='
  query {
    repository(owner: "OWNER", name: "REPO") {
      pullRequest(number: PR_NUMBER) {
        reviewThreads(first: 100) {
          nodes {
            id
            isResolved
            comments(first: 10) {
              nodes {
                id
                databaseId
                body
                path
                line
              }
            }
          }
        }
      }
    }
  }
'
```

2. 各指摘に対して判断・対応:
   - **🔧 [要修正]** → 原則として修正する
   - **💡 [提案]** → 合理的なら修正、そうでなければ理由付きで見送り
   - **❓ [質問]** → 回答をリプライとして記録

3. 各コメントにリプライを投稿:
```bash
# 対応した場合
gh api repos/OWNER/REPO/pulls/PR_NUMBER/comments/COMMENT_ID/replies \
  -f body="✅ 対応しました: (修正内容の簡潔な説明)"

# 見送った場合
gh api repos/OWNER/REPO/pulls/PR_NUMBER/comments/COMMENT_ID/replies \
  -f body="⏭️ 見送り: (見送った理由)"

# 質問への回答
gh api repos/OWNER/REPO/pulls/PR_NUMBER/comments/COMMENT_ID/replies \
  -f body="💬 回答: (回答内容)"
```

4. 対応済みスレッドをresolve:
```bash
gh api graphql -f query='
  mutation {
    resolveReviewThread(input: {threadId: "THREAD_NODE_ID"}) {
      thread { isResolved }
    }
  }
'
```

5. 変更をコミットしてpush:
```bash
git add <変更したファイル>
git commit -m "レビュー指摘対応 (iteration N)"
git push
```

6. Step 3 に戻る

### Step 6: サマリー

ループ完了後、PRにサマリーコメントを投稿:

```bash
gh pr comment PR_NUMBER -b "## レビュー指摘対応 完了サマリー

- イテレーション: N/3
- 残り未resolveスレッド: X件
- 終了理由: (新規指摘なし / 最大回数到達 / エラー)"
```

## エラーハンドリング

- `claude -p` が失敗 → ループを終了してユーザーに報告
- `git push` が失敗 → ループを終了してユーザーに報告
- 最大イテレーション(3回)到達 → サマリーを残して終了

## 重要なルール

- レビューは必ず `claude -p` の別セッションで行う（バイアス排除のため）
- 修正はメインセッションで行う
- 全ての判断（対応/見送り）はPRコメントのリプライとして記録する
- resolve済みの指摘は再度指摘しない
