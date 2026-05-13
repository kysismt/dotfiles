---
allowed-tools: Bash(gh *), Bash(git *), Bash(claude *), Bash(cat *), Bash(mktemp *), Bash(rm *), Edit, Write, Read, Grep, Glob
description: 実装直前の詳細プラン（spec）策定→レビュー→修正を自走するループ（Issue or PR）
---

実装直前の詳細プラン/spec を策定し、セルフレビュー・修正を自走で繰り返す。
成果物は GitHub Issue または PR（ユーザーの指示で判断）。

合意済みの方針（ユーザーから与えられた前提 / 既存 Issue の論点と推奨案）を与件として扱い、その範囲内で詳細化する。**方針を覆す必要が生じた場合は、このループを中断してユーザーに確認する**。

## ユーザーの指示
$ARGUMENTS

## モード判定

ユーザーの指示から、成果物を Issue と PR のどちらにするか判断する:
- 「Issueで」「issueに」等 → Issue モード
- 「PRで」「specファイルで」等 → PR モード
- 明示がなければ Issue モードをデフォルトとする

`$ARGUMENTS` に Issue 番号（`#12345` / URL 等）が含まれる場合、**その Issue の合意済みの方針を前提として読み込む**:

```bash
gh issue view <issue_number> --json title,body,comments
```

方針が固まっていない（議論が未収束）な場合はユーザーに確認。

---

## Step 0: コードベース調査 (全モード共通、プラン策定前に必ず実行)

プランの具体性を確保するため、コードを書く前にまず既存コードを徹底的に調査する。

### 調査内容
1. **関連ファイルの特定**: ユーザーの指示に関連するファイル・ディレクトリを Grep / Glob で探索
2. **既存パターンの把握**: 類似の機能がどう実装されているか、具体的なコードを読む
   - Model定義、Serializer、View、UseCase、テストのパターン
   - URL設計、権限制御のパターン
3. **依存関係の洗い出し**: 変更が影響するファイル・関数を特定
4. **再利用可能なコードの特定**: 既存のユーティリティ、基底クラス、ミックスインで使えるもの

### 調査結果のプランへの反映
プランには以下を必ず含める:
- **変更対象ファイル一覧**: フルパスで列挙
- **参考にする既存実装**: 「`path/to/file.py` の `ClassName` パターンに倣う」のように具体的に
- **新規作成するファイル/クラス/関数**: 名前と責務を明記
- **データの流れ**: 入力→処理→出力を具体的なクラス名/関数名で記述
- **エッジケース**: 具体的な条件分岐とその処理

合意済みの方針と矛盾する構成が必要と判断された場合は、ここで中断してユーザーに確認する。

---

## Issue モード

### Step 1: プラン策定 → Issue作成

Step 0 の調査結果を踏まえ、プラン/specを策定してGitHub Issueとして作成する:

```bash
gh issue create --title "[spec] タイトル" --body "プラン本文(Markdown)"
```

Issue本文にはプランの全内容を記載する。

### Step 2-4: レビュー→修正ループ (最大3回)

#### Step 2: レビュー (別セッション)

`claude -p` で別セッションのレビューClaude を起動する。

```bash
OWNER=$(gh repo view --json owner -q '.owner.login')
REPO=$(gh repo view --json name -q '.name')
ISSUE_NUMBER=<作成したIssue番号>

# Issue本文を取得
ISSUE_BODY=$(gh issue view $ISSUE_NUMBER --json body -q '.body')

claude -p \
  "あなたはプラン/specのレビュアーです。
以下のプランをレビューし、問題があればIssueコメントとして投稿してください。

## レビュー観点

### 具体性チェック (最重要)
以下が欠けている場合は必ず 🔧 [要修正] で指摘する:
- 変更対象のファイルパスが具体的に列挙されているか
- 新規作成するクラス/関数の名前と責務が明記されているか
- 既存のどのパターン/実装に倣うかが具体的に示されているか（ファイルパス付き）
- データの流れが具体的なクラス名/関数名で記述されているか

### 完全性
- 漏れている要件、考慮されていないエッジケースはないか
- 実現可能性（技術的に無理がないか、既存アーキテクチャと矛盾しないか）
- リスクの洗い出し（パフォーマンス、セキュリティ、マルチテナント）
- 段階的な実装が可能か（一度に全部やらず分割できるか）
- CLAUDE.md やプロジェクトルールとの整合性

## 既存コメントの確認
まず既存のIssueコメントを確認し、既に議論済みの内容は繰り返さない:
gh api repos/${OWNER}/${REPO}/issues/${ISSUE_NUMBER}/comments --jq '.[].body'

## 指摘の投稿
問題があればIssueコメントとして投稿する:
gh api repos/${OWNER}/${REPO}/issues/${ISSUE_NUMBER}/comments -f body='指摘内容'

各コメントの先頭にプレフィックスをつける:
- 🔧 [要修正]: 修正が必要な問題
- 💡 [提案]: より良いアプローチの提案
- ❓ [質問]: 意図の確認

問題がなければコメントを投稿しない。

## プラン内容
${ISSUE_BODY}"
```

#### Step 3: 新規指摘の確認

レビュー前後のコメント数を比較して新規指摘の有無を判定:

```bash
# コメント数を取得
gh api repos/OWNER/REPO/issues/ISSUE_NUMBER/comments --jq 'length'
```

- 新規コメント0件 → ループ終了、Step 5へ
- 1件以上 → Step 4へ

#### Step 4: 修正 (メインセッション)

1. Issueの最新コメントを読む:
```bash
gh api repos/OWNER/REPO/issues/ISSUE_NUMBER/comments --jq '.[-N:][] | {id, body}'
```

2. 各指摘に対して判断・対応:
   - **🔧 [要修正]** → プランを修正
   - **💡 [提案]** → 合理的なら採用、そうでなければ見送り
   - **❓ [質問]** → 回答

3. Issue本文を更新:
```bash
gh issue edit ISSUE_NUMBER --body "更新されたプラン本文"
```

4. 各コメントにリプライ:
```bash
# 対応した場合
gh api repos/OWNER/REPO/issues/ISSUE_NUMBER/comments -f body="✅ 対応しました: (内容) (re: #COMMENT_ID)"

# 見送った場合
gh api repos/OWNER/REPO/issues/ISSUE_NUMBER/comments -f body="⏭️ 見送り: (理由) (re: #COMMENT_ID)"

# 質問への回答
gh api repos/OWNER/REPO/issues/ISSUE_NUMBER/comments -f body="💬 回答: (内容) (re: #COMMENT_ID)"
```

5. Step 2 に戻る

### Step 5: サマリー

ループ完了後、Issueにサマリーコメントを投稿:

```bash
gh api repos/OWNER/REPO/issues/ISSUE_NUMBER/comments \
  -f body="## spec-loop 完了サマリー

- イテレーション: N/3
- 終了理由: (新規指摘なし / 最大回数到達 / エラー)
- プランはIssue本文に反映済みです"
```

---

## PR モード

### Step 1: spec作成 → PR作成

1. ユーザーの指示に従ってspecファイルを作成（例: `docs/specs/...`）
2. 新しいブランチを作成してコミット
3. `gh pr create` でPR作成

### Step 2-4: レビュー→修正ループ (最大3回)

#### Step 2: レビュー (別セッション)

`~/.claude/commands/review-prompt.md` の内容を読み取り、`claude -p` でレビュー実行。
ただしレビュー観点はspec向けに以下を追加:
- specの完全性
- 実現可能性
- 既存アーキテクチャとの整合性

#### Step 3: 新規指摘の確認

GraphQLで未resolveスレッド数を確認する。

#### Step 4: 修正 (メインセッション)

PRコメントを読んでspec修正。コメントにリプライ → resolve → commit & push。

### Step 5: サマリー

PRにサマリーコメントを投稿。

---

## エラーハンドリング

- `claude -p` が失敗 → ループを終了してユーザーに報告
- `gh` コマンドが失敗 → ループを終了してユーザーに報告
- 最大イテレーション(3回)到達 → サマリーを残して終了

## 重要なルール

- レビューは必ず `claude -p` の別セッションで行う（バイアス排除のため）
- 修正はメインセッションで行う
- 全ての判断（対応/見送り）はIssueコメントまたはPRコメントとして記録する
- 既に議論済みの指摘は繰り返さない
- 合意済みの方針は与件として扱う。覆す必要があれば中断してユーザーに確認
