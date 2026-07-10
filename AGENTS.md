# AGENTS.md

このリポジトリは **Cursor Cloud Agent 汎用チャット用の scaffold** です。アプリケーションのコードベースではありません。

## プロジェクト概要

- 目的: Claude や ChatGPT のような対話型 AI として Cursor のサブスクリプション内で LLM とやり取りする
- 中身: 設定ファイルのみ。ビルド対象のコードは含まない
- 背景: Cloud Agent の Web UI 起動にはリポジトリが必要なため、空の scaffold を用意している（[Cursor フォーラムの推奨](https://forum.cursor.com/t/love-cursor-but-why-not-allow-repo-less-cloud-agents/160384)）

## Cursor Cloud specific instructions

### 環境

依存パッケージはありません。`install` スクリプトは即座に完了します。

### エージェントの振る舞い

- ユーザーのプロンプトは **汎用チャット・調査・文章作成・思考整理** として扱う
- **明示的な依頼がない限り**、ファイルの編集・ブランチ作成・コミット・PR 作成は行わない
- コード例や表・リストが必要な場合は、**会話内に記載**する（リポジトリへの書き込みはしない）
- ユーザーが「このリポジトリに〇〇を追加して」と明示した場合のみ、ファイル変更を検討する
