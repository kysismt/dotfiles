---
allowed-tools: Bash(gh *), Bash(git *), Bash(claude *), Bash(cat *), Bash(mkdir *), Bash(mktemp *), Bash(rm *), Bash(date *), Bash(jq *), Read, Grep, Glob, Write
description: PRを複数観点で並列レビューし、採点サマリーを提示する（GitHubへの投稿はユーザー指示後に一括実施）
---

指定された PR を複数の専門観点で並列レビューし、候補をローカルに保存 → メタレビュアーが A/B/C 採点 → サマリーを提示する。**GitHub への投稿はこのスキル内では行わない**（ユーザーが次のターンで明示指示した場合のみ、メインエージェントが保存済み JSON を読んで POST する）。修正ループも行わない。

## ユーザーの指示
$ARGUMENTS

## 全体フロー

### Step 1: 入力パース

`$ARGUMENTS` から以下を抽出する:
- **PR 番号**: 最初に現れる数字列
- **自然言語補足**: 残りの文字列（例: 「マイグレーションと性能を重点的に」「フロントは見なくていい」）

リポジトリ情報とワークディレクトリを準備:
```bash
OWNER=$(gh repo view --json owner -q '.owner.login')
REPO=$(gh repo view --json name -q '.name')
PR_NUMBER=<抽出したPR番号>
START_TIME=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
STAMP=$(date -u +"%Y%m%dT%H%M%SZ")
WORKDIR=~/.claude/review-multi/${OWNER}-${REPO}-${PR_NUMBER}-${STAMP}
mkdir -p "$WORKDIR"
```

### Step 2: 変更内容の把握

```bash
# base branch と HEAD SHA 取得
BASE=$(gh pr view $PR_NUMBER --json baseRefName -q '.baseRefName')
HEAD_SHA=$(gh pr view $PR_NUMBER --json headRefOid -q '.headRefOid')

# 変更ファイル一覧
gh pr diff $PR_NUMBER --name-only
```

投稿時に使うメタデータを保存:
```bash
cat > "$WORKDIR/meta.json" <<EOF
{
  "owner": "$OWNER",
  "repo": "$REPO",
  "pr_number": $PR_NUMBER,
  "base": "$BASE",
  "head_sha": "$HEAD_SHA",
  "started_at": "$START_TIME"
}
EOF
```

既に resolved 済みのスレッドを取得（重複指摘防止のため各サブプロセスに渡す）:
```bash
RESOLVED_SUMMARY=$(gh api graphql -f query='
  query {
    repository(owner: "'"$OWNER"'", name: "'"$REPO"'") {
      pullRequest(number: '"$PR_NUMBER"') {
        reviewThreads(first: 100) {
          nodes {
            isResolved
            comments(first: 1) { nodes { body path line } }
          }
        }
      }
    }
  }
' --jq '[.data.repository.pullRequest.reviewThreads.nodes[]
        | select(.isResolved)
        | .comments.nodes[0]
        | {path, line, body}]')
```

### Step 3: 観点の自動選択

変更ファイル一覧を見て、以下のテーブルで観点を ON/OFF 決定する:

| 観点 | 発火条件 | プロンプトソース |
|---|---|---|
| general | 常に ON | `~/.claude/commands/review-prompt.md` |
| multitenant | バックエンドコード変更があり、ORM クエリ呼び出し（`.filter(` / `.objects.` 等）を含む | `.claude/agents/multitenant-reviewer.md` |
| backend | アプリケーションレイヤ（views / serializers / usecases / controllers / services 等）のいずれかが変更されている | `.claude/agents/backend-reviewer.md` |
| migration | `migrations/` 配下のファイルが追加/変更されている | `.claude/agents/migration-reviewer.md` |
| security | 常に ON | 下記インライン |
| frontend | `.tsx` / `.ts` / `.jsx` / `.js` / `.scss` のいずれかが変更されている | 下記インライン |
| performance | 自然言語補足で明示要求された場合のみ | 下記インライン |
| business | `.py` / `.tsx` / `.ts` のいずれかが変更されている（テスト/設定のみの変更は除く） | 下記インライン |

#### 自然言語補足の解釈

メインセッションの判断で以下を適用する:
- 「〜を重点的に / 〜も見て / 〜を追加で」→ 該当観点を強制 ON
- 「〜は見なくていい / 〜はスキップ / 〜は除外」→ 該当観点を OFF
- 「〜に集中して / 〜だけ」→ 該当観点のみ ON、他は全部 OFF（general は残す）

#### security 観点のインラインプロンプト
```
あなたはセキュリティレビュアーです。以下を確認してください:
- 認証・認可の漏れ（権限デコレータの有無、request.user の検証）
- 入力値検証の漏れ（SQLインジェクション、XSS、パストラバーサル）
- シークレット/認証情報のハードコード
- CSRF / オープンリダイレクト / SSRF
- 信頼できない入力から eval / exec / pickle / yaml.load に渡していないか
FP を減らすため、具体的な攻撃シナリオが書ける指摘のみ候補に挙げること。
```

#### frontend 観点のインラインプロンプト
```
あなたはフロントエンド実装のレビュアーです。以下を確認してください:
- `.claude/rules/frontend-style.md` / `client-patterns.md` / `client-structure.md` のルールに従っているか
- コンポーネントの責務分離（ビジネスロジックとプレゼンテーション）
- 状態管理（useState の濫用、不要な再レンダリング）
- アクセシビリティ（aria 属性、キーボード操作）
- i18n（ハードコードされた日本語/英語）
- 型の抜け（any の濫用、as の強制キャスト）
```

#### performance 観点のインラインプロンプト
```
あなたはパフォーマンスレビュアーです。以下を確認してください:
- N+1 クエリ（Serializer 内の外部アクセス、ループ内の DB アクセス）
- 不要な all() / count() / len() の呼び出し
- バルク処理化すべき逐次処理
- キャッシュ可能な計算の反復
- フロントの重い再レンダリング、大きなリスト未仮想化
具体的な負荷増加の根拠を添えて候補に挙げること。
```

#### business 観点のインラインプロンプト
```
あなたはビジネスロジック/ドメインレビュアーです。以下を確認してください:
- 仕様との整合性: PR 本文 / Issue / コミットメッセージに書かれた意図と実装が一致しているか
- 条件分岐の業務的妥当性: if/elif/else の各パスが業務上ありうる状態を正しく扱っているか、取りこぼしがないか
- データ整合性: 複数テーブル/モデルをまたぐ更新で片方だけ成功する状態が生じないか、論理削除と物理削除の使い分けが正しいか
- 類似機能との振る舞い一致: 同じリポジトリ内の類似 View/UseCase/コンポーネントと比べて、特別な理由なく振る舞いが異なる箇所がないか
- エッジケース: 0件 / 1件 / 大量件数、null / 空文字 / 過去日付 / 未来日付、権限のないユーザー、他テナントのデータが紛れ込むケース
- 既存機能への影響: 変更箇所を呼び出している他機能が壊れないか

仕様ドキュメントがない前提で、以下を根拠に判断する:
- PR 本文・Issue 本文（`gh pr view` / `gh issue view`）
- 類似実装（同ディレクトリの他ファイル、過去のコミット）
- テストコード（何が期待されているか）
- コード内コメント

推測に過ぎない指摘は避け、根拠（どのファイルのどの実装と比べたか）を必ず添えること。
```

### Step 4: 観点ごとの並列レビュー（候補を JSON で保存、投稿はしない）

各有効観点について `claude -p` を `run_in_background=true` で投入し、並列実行する。

**重要**: `--allowedTools` から GitHub への POST 系 (`gh api repos/*/comments` 等) を除外する。これは構造的な担保であり、テキスト指示だけでは弱い。

プロンプト雛形:
```bash
PERSPECTIVE_PROMPT=$(cat <観点のソースファイル>)  # インラインの場合は heredoc
OUTFILE="$WORKDIR/candidates-${PERSPECTIVE}.json"

claude -p --allowedTools "Bash(gh pr view *) Bash(gh pr diff *) Bash(gh issue view *) Bash(git diff *) Bash(git log *) Bash(git show *) Read Grep Glob Write" \
  "あなたは PR #${PR_NUMBER} の【${PERSPECTIVE}】専門レビュアーです。
リポジトリ: ${OWNER}/${REPO}
base branch: ${BASE}

## 既に resolved 済みの指摘（繰り返さない）
${RESOLVED_SUMMARY}

## 追加の指示（ユーザーから）
${NOTES_FOR_THIS_PERSPECTIVE}

## 観点別レビュー手順
${PERSPECTIVE_PROMPT}

## 変更内容の確認
git diff origin/${BASE}...HEAD で変更内容を確認し、上記観点に該当する問題のみ候補に挙げる。
他観点の問題は挙げない（重複を避けるため）。

## 出力先
指摘は **必ず** '${OUTFILE}' に JSON 配列として Write ツールで書き出すこと。
**GitHub へのコメント投稿は絶対に行わない**（このスキル全体で投稿は最終段のユーザー指示後にまとめて実施する）。

## 候補 1 件の JSON スキーマ
{
  \"perspective\": \"${PERSPECTIVE}\",
  \"prefix\": \"要修正\" | \"提案\" | \"質問\",
  \"path\": \"<ファイルパス>\",
  \"line\": <行番号>,
  \"side\": \"RIGHT\",
  \"start_line\": <複数行のとき開始行、単行なら null>,
  \"start_side\": \"RIGHT\" or null,
  \"body\": \"[${PERSPECTIVE_TAG}] <絵文字>[プレフィックス] <本文>\",
  \"rationale\": \"<メタレビュー向けの根拠: どのコードや既存実装を参照したか>\"
}

body の先頭タグ絵文字は観点によって異なる:
- 🏢 multitenant / 🐍 django / 🗄️ migration / 🔐 security / 🎨 frontend / ⚡ performance / 💼 business / 📋 general

## 指摘が 0 件の場合
'${OUTFILE}' に空配列 [] を書き出すこと（後段で扱いやすくするため）。

レビュー対象のコードは変更してはいけない（読み取り専用）。"
```

全プロセスの完了を `Monitor` ツールで待つ。

### Step 4.5: メタレビュー（新設）

全観点のレビューが完了したら、**別セッション 1 本** の `claude -p` を起動し、候補を採点・統合する。別セッションにするのはバイアス排除（観点別レビュアーの独立性を維持したまま、第三者視点で採点するため）。

```bash
claude -p --allowedTools "Bash(gh pr view *) Bash(gh pr diff *) Bash(gh issue view *) Bash(git diff *) Bash(git show *) Read Grep Glob Write" \
  "あなたは PR #${PR_NUMBER} のメタレビュアーです。
リポジトリ: ${OWNER}/${REPO}
base branch: ${BASE}
HEAD SHA: ${HEAD_SHA}

## タスク
複数の観点別レビュアーが書き出した候補 JSON を読み込み、以下を行う:

1. 各候補に \`score\` ∈ {A, B, C} と 1 行の \`meta_reason\` を付与する
   - A: diff と PR 意図に即して明確に妥当。投稿推奨
   - B: 妥当だが解釈幅あり or 根拠が弱い。人間判断を要する
   - C: 誤爆 / 推測過多 / 既存仕様の誤解の疑い。却下推奨
   - **A 判定する前に、指摘の前提となる事実（変数の起点、呼び出し関係、フィールドの生成元 API 等）がコードで検証できるか確認する。根拠に不確定要素が残る場合は B に留める**
2. 同じ path で近接する line（±3 行程度）の候補が同趣旨なら、共通の \`merged_group_id\`（文字列、例: 'g1'）を付与し、グループ内で **最良 1 件のみ** に \`kept_group_winner: true\` を付与する。他候補には \`kept_group_winner: false\` と \`dropped_reason\`（例: 'g1 では security の方が根拠が強く採用'）を付与する。採用側の \`body\` には、他候補から取り込むべき根拠があれば織り込む（重複カウントを減らすため、グループに属さない単独候補には \`merged_group_id: null\`, \`kept_group_winner: true\` を付与）
3. 全候補を統合して '${WORKDIR}/scored.json' に Write する（採用 / 不採用両方を含む）
4. 人間向けサマリーを '${WORKDIR}/summary.md' に Write する

## 入力ファイル
${WORKDIR}/candidates-*.json（Glob で列挙して順に Read）

## 参照情報
- PR diff: gh pr diff ${PR_NUMBER}
- PR 本文: gh pr view ${PR_NUMBER} --json title,body,labels
- 必要なら gh issue view で紐づく Issue の本文も確認

## scored.json のスキーマ
元候補の全フィールドに加え、{ score, meta_reason, merged_group_id, kept_group_winner, dropped_reason } を追加した JSON 配列。採用 / 不採用両方の候補を含める。

## summary.md のフォーマット
以下の構造で Markdown を書くこと。A/B/C セクションには \`kept_group_winner: true\` の候補のみを掲載する（重複は削除）。

## 複数観点レビュー候補（未投稿）

- 対象: ${OWNER}/${REPO} #${PR_NUMBER}
- 実施観点: <カンマ区切り>
- 候補件数: A=<数> / B=<数> / C=<数> （計 <合計・採用ベース>）
- 重複削除: <数> 件（詳細は末尾）
- 保存先: ${WORKDIR}

### A（投稿推奨）
1. [<観点タグ>] <絵文字>[<プレフィックス>] \`<path>:<line>\`
   本文: <body から観点タグを除いたもの>
   メタ判断: <meta_reason>
2. ...

### B（判断保留）
（同じ形式）

### C（却下推奨）
（同じ形式）

### 重複により削除
- \`<path>:<line>\` [<観点タグ>] — <dropped_reason>
（\`kept_group_winner: false\` の候補を 1 行ずつ列挙。無ければこのセクションを省略）

**GitHub への投稿はしない**。Write 以外で書き込み系の副作用を起こさないこと。"
```

### Step 5: ユーザーへの提示（現行の PR コメント投稿を置き換え）

メタレビュー完了後、メインセッションが `${WORKDIR}/summary.md` の中身を Read してそのまま画面に出す。続けて次の案内を必ず添える:

```
GitHub への投稿はまだ行っていません。投稿する場合は以下のいずれかの形で指示してください:
- 「A だけ投稿」
- 「#3 を除外して全部投稿」
- 「#1, #4, #7 を投稿」
- 「全部却下」

候補データ: ${WORKDIR}/scored.json
HEAD SHA: ${HEAD_SHA}（投稿時はこの SHA を commit_id に使う）
```

**スキルの処理はここで終了する**。PR へのサマリーコメント投稿も含め、GitHub への書き込みはこのスキル内では一切行わない。

## 投稿ステップ（スキル外、参考）

ユーザーが次のターンで投稿を指示した場合、メインエージェントは:

1. サマリーに記載した `${WORKDIR}/scored.json` と `${WORKDIR}/meta.json` を Read する
2. ユーザーの指示を解釈し、投稿対象の候補をフィルタする（A のみ / 除外番号 / 個別指定 等）
3. 各候補を次のように POST:
   ```bash
   gh api repos/${OWNER}/${REPO}/pulls/${PR_NUMBER}/comments \
     -f body="<body>" \
     -f commit_id="${HEAD_SHA}" \
     -f path="<path>" \
     -F line=<line> \
     -f side="RIGHT"
   ```
   複数行コメントの場合は `start_line` / `start_side` も指定。
4. 投稿件数と失敗（あれば）を報告する

これは `/review-multi` スキルからは独立したフロー。スキル実行中の `claude -p` には POST 権限を与えない前提なので、投稿は必ずメインエージェントが行う。

## エラーハンドリング

- ある観点の `claude -p` が失敗 → `candidates-<perspective>.json` が無い or 不正 JSON。メタレビュアーは該当観点を「失敗」として summary.md の最後に列挙する
- `gh pr view` が失敗（PR 不存在/権限なし）→ 即座に中止してユーザーに報告
- 全観点で 0 件 → summary.md に「指摘なし」と明記して終了（ユーザーへの案内も「投稿なし」で締める）

## 重要なルール

- レビューは必ず `claude -p` の別セッションで行う（バイアス排除）
- 観点ごとにセッションを分けて並列起動する（他観点の問題を挙げさせない）
- **どの `claude -p` にも GitHub への POST 権限（`gh api repos/*/comments` 等）を渡さない**。これが投稿保留の構造的担保
- 全候補の `body` には `[<観点タグ>]` を先頭に付与（後段集計とユーザーの視認性のため）
- 既に resolved 済みのスレッドと同じ指摘は出さない
- 修正ループは行わない。修正が必要ならレビュー対応スキルを別途実行する
- スキル終了時点で GitHub 上の PR には **一切書き込みがない** 状態であること
