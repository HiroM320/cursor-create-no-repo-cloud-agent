# cursor-create-no-repo-cloud-agent

Cursor Cloud Agent を汎用チャットとして使うための GitHub Actions ランチャーです。Claude や ChatGPT のような対話型 AI の代替として、Cursor のサブスクリプション内で LLM とやり取りできます。

リポジトリを紐づけずに no-repo agent を起動するため、コードベースの変更ではなく、調査・文章作成・アイデア出しなどの汎用タスクに向いています。

## 前提条件

- **Cursor 有料プラン**（Pro 以上）— Cloud Agents API の利用に必要です
- **GitHub アカウント** — ワークフローを実行するリポジトリが必要です

## セットアップ手順

### 1. リポジトリの用意

このリポジトリを **フォーク** するか、**Use this template** から新しいリポジトリを作成してください。

### 2. Cursor API キーの生成

1. [Cursor Dashboard](https://cursor.com/dashboard) を開く
2. **Settings** → **API Keys** に移動
3. 新しい API キーを生成し、安全な場所に保存する

### 3. GitHub Secrets の登録

1. GitHub リポジトリの **Settings** → **Secrets and variables** → **Actions** を開く
2. **New repository secret** をクリック
3. 名前: `CURSOR_API_KEY`、値: 手順 2 で生成した API キー

## 使い方

GitHub リポジトリの **Actions** タブから、各ワークフローを手動実行します（**Run workflow**）。

### Launch Cursor Cloud Agent

no-repo agent を起動し、指定したプロンプトで会話を開始します。

| 入力 | 必須 | 説明 |
| --- | --- | --- |
| `prompt` | はい | エージェントへの指示（質問やタスク） |
| `model_id` | いいえ | 使用するモデル ID。空欄の場合は Cursor のデフォルトモデルを使用 |
| `agent_name` | いいえ | エージェントの表示名。空欄の場合は `Chat YYYY-MM-DD_HH:MM` を自動生成 |

**実行手順:**

1. Actions タブ → **Launch Cursor Cloud Agent** を選択
2. **Run workflow** をクリック
3. `prompt` に指示を入力（例: 「Rust の所有権について初心者向けに説明して」）
4. 必要に応じて `model_id` と `agent_name` を入力
5. **Run workflow** で実行

### List Cursor Models

利用可能なモデル一覧を取得します。`model_id` に指定する値の確認に使います。

**実行手順:**

1. Actions タブ → **List Cursor Models** を選択
2. **Run workflow** をクリック（入力項目なし）

### List Cursor Agents

既存の Cloud Agent 一覧を取得します。

| 入力 | 必須 | 説明 |
| --- | --- | --- |
| `limit` | いいえ | 取得件数（デフォルト: 10、最大: 100） |

**実行手順:**

1. Actions タブ → **List Cursor Agents** を選択
2. **Run workflow** をクリック
3. 必要に応じて `limit` を変更

## 起動後の操作

ワークフロー実行後、各ジョブの **Summary** タブに結果が表示されます。

1. Summary に表示される **URL**（`https://cursor.com/agents/bc-...`）をクリック
2. Cursor の Web ダッシュボードでエージェントとの会話を継続
3. 追加の質問やフォローアップはダッシュボード上で行う

## 補足: API の `prompt` フィールドについて

Cursor Cloud Agents API v1 では、`prompt` フィールドはオブジェクト形式 `{ "text": "..." }` が公式ドキュメントで推奨されています。本リポジトリのワークフローではこの形式を使用しています。

API のバージョンや実装によっては、文字列を直接渡す形式（`"prompt": "テキスト"`）も受け付ける場合があります。カスタムスクリプトを書く際は、まず `{ "text": "..." }` 形式を試し、エラーが返る場合に文字列形式を検討してください。

同様に、`model` フィールドは `{ "id": "model-name" }` のオブジェクト形式です。v0 API では文字列で指定していましたが、v1 ではオブジェクト形式が正しい形式です。

## ローカルでの API キー管理（参考）

GitHub Actions 以外で API を試す場合は、`.env.example` を `.env` にコピーしてキーを設定できます。

```bash
cp .env.example .env
# .env を編集して CURSOR_API_KEY を設定

# API キー検証
curl -s -u "$(grep CURSOR_API_KEY .env | cut -d= -f2):" \
  https://api.cursor.com/v1/me | jq .
```

## ライセンス

[MIT License](LICENSE)
