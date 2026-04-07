# AI開発コンテキスト
Thread: git-init-20260407
最終更新: 2026-04-07 14:55

## プロジェクト概要

`/home/kosame/github/konsole-manager`（Python + Poetry + PyQt6 製の KDE Konsole リモコンアプリ）を git 化し、`.gitignore` を整備したうえで既存の `docs/` 配下を初回コミットする。

## 実行方式

サブエージェント順次実行（T1 → T2）。`.gitignore` の作成とコミットが順序依存のため並列化しない。
- T1: `quick-edit` で `.gitignore` を新規作成
- T2: `git-operator` で `git init` → ステージング → 初回コミット

## タスク一覧

| ID | タスク名 | 並列 | Agent | 依存 | 状態 | ファイル |
|----|---------|------|-------|------|------|----------|
| T1 | `.gitignore` 作成（Python + Poetry + PyQt6 + IDE 用） | ❌ | quick-edit | - | pending | tasks/T1.md |
| T2 | `git init` 実行と既存ファイルの初回コミット | ❌ | git-operator | T1 | pending | tasks/T2.md |

## 依存関係図

```
T1 (.gitignore作成) ─→ T2 (git init + 初回コミット)
```

## 技術仕様

### 対象ディレクトリ

- ルート: `/home/kosame/github/konsole-manager`
- 既存ファイル: `docs/context.md`, `docs/T01_setup.md` 〜 `docs/T12_e2e_docs.md`（計 13 ファイル）
- 既存の git 状態: 未初期化（`.git/` ディレクトリなし、`.gitignore` なし）

### `.gitignore` 方針

Python (Poetry) + PyQt6 プロジェクト向けの標準的な無視パターンを採用する。グローバル `~/.config/git/ignore` には依存させず、リポジトリ内で完結させる。

| カテゴリ | パターン | 補足 |
|---------|---------|------|
| Python バイトコード | `__pycache__/`, `*.pyc`, `*.pyo`, `*.pyd` | |
| Python ビルド成果物 | `build/`, `dist/`, `*.egg-info/`, `*.egg` | |
| Poetry 仮想環境 | `.venv/`, `venv/`, `env/` | `poetry.lock` は **コミット対象**（無視しない） |
| Poetry キャッシュ | `.poetry-cache/` | |
| テスト・カバレッジ | `.pytest_cache/`, `.coverage`, `htmlcov/`, `.tox/`, `.mypy_cache/`, `.ruff_cache/` | |
| PyQt6 関連 | `*.qmlc`, `*.jsc`, `__pycache__/` | UIファイルから生成される `*_ui.py` は基本コミット対象 |
| ログ | `*.log` | ただし `docs/` 配下は対象外（後述） |
| 状態ファイル | `~/.local/state/konsole-manager/` 配下のログは元々リポジトリ外なので除外不要 | |
| IDE / OS | `.idea/`, `.vscode/`, `*.swp`, `*.swo`, `.DS_Store`, `Thumbs.db` | |
| ローカル設定 | `.env`, `.env.local`, `*.local` | |
| AI ツール作業領域 | `.ai/pipeline/`, `.ai/cache/` | `.ai/planning/` は **コミット対象**（残す） |

> `*.log` の例外について: `docs/` 配下に拡張子 `.log` のファイルは現状存在しない（13 ファイルすべて `.md`）ため、`!docs/**` のような否定パターンは不要。将来 `docs/*.log` を追加したくなった場合のみ追記する。
> `.ai/` 全体を無視せず、`.ai/planning/` は計画履歴として残す方針。`.ai/pipeline/` 配下は実行時生成物なので無視する。

### 初回コミット内容

- 対象ファイル（合計 16 ファイル）:
  - `.gitignore`（T1 で作成）
  - `docs/context.md`
  - `docs/T01_setup.md` 〜 `docs/T12_e2e_docs.md`（12 ファイル）
  - `.ai/planning/git-init-20260407/context.md`
  - `.ai/planning/git-init-20260407/tasks/T1.md`
  - `.ai/planning/git-init-20260407/tasks/T2.md`
- **対象外**: `.ai/planning/git-init-20260407/plan-review-*.md`（存在しても本初回コミットには含めない。Untracked のままにする）
- コミットメッセージ案: `🎉 初回コミット: docs/ と .gitignore を追加`
  - 本文に「Python (Poetry) + PyQt6 用の .gitignore を整備、`docs/` 配下の T01〜T12 設計書をリポジトリに登録」を記載
- ブランチ: 新規 init 時はデフォルトブランチを `main` に明示（`git init -b main`）。既存リポジトリの場合は現状ブランチを使用しリネームしない
- ユーザー設定: `git config user.name` / `user.email` はグローバル設定に依存。未設定時はコミットが失敗するため、T2 手順 3 で `[ -z "$(git config user.name)" ]` 形式の判定スクリプトで事前確認し、未設定なら停止する

### 注意事項

- 既に `.git/` が存在する場合、T2 は `git init` をスキップして既存リポジトリを使う
- `git add` 時に予期せぬファイル（バイナリ・キャッシュ等）が含まれていないか `git status` で確認してからコミットする
- リモートの追加（`git remote add origin ...`）と push は本計画のスコープ外

## 参考資料

- 既存ドキュメント: `/home/kosame/github/konsole-manager/docs/context.md`（プロジェクト全体の設計）
- GitHub 提供 Python `.gitignore` テンプレート: https://github.com/github/gitignore/blob/main/Python.gitignore
- Poetry 公式ドキュメント（lock ファイル方針）: https://python-poetry.org/docs/basic-usage/#commit-your-poetrylock-file-to-version-control
