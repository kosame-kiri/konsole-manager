# タスク: プロジェクトセットアップ（Poetry + PyQt6）
ID: T01
Thread: konsole-manager-init
Agent: cli-builder
状態: pending

## 概要

KonsoleManager を実装可能な状態にする。Poetry プロジェクトを初期化し、PyQt6 と開発ツールチェーン（pytest, ruff, mypy）を導入する。`python -m konsole_manager` で空の QApplication が起動するところまで通す。

## 実装詳細

### 1. ファイル/ディレクトリ作成

```
/home/kosame/github/KonsoleManager/
├── pyproject.toml              # 新規
├── README.md                   # 新規（最低限）
├── .gitignore                  # 新規（Python + Qt 用）
├── .python-version             # 新規（3.11）
├── src/konsole_manager/
│   ├── __init__.py             # __version__ = "0.0.1"
│   ├── __main__.py             # from .app import main; main()
│   ├── app.py                  # main() 定義
│   └── constants.py            # APP_NAME, APP_ID 等
└── tests/
    ├── __init__.py
    └── unit/__init__.py
```

### 2. pyproject.toml 主要設定

- `[tool.poetry]` name="konsole-manager", version="0.0.1", license="GPL-3.0-or-later"
- 依存:
  - `python = "^3.11"`
  - `PyQt6 = "^6.7"`
- 開発依存:
  - `pytest = "^8"`
  - `pytest-qt = "^4.4"`（QApplication フィクスチャ用）
  - `ruff = "^0.6"`
  - `mypy = "^1.11"`
  - `PyQt6-stubs` （型情報）
- `[tool.poetry.scripts]` `konsole-manager = "konsole_manager.app:main"`
- `[tool.ruff]` line-length=100, target-version="py311"
- `[tool.mypy]` strict=true, exclude=tests

### 3. `src/konsole_manager/app.py`

- 関数 `main() -> int` を定義
- `QApplication([])` を生成
- `QApplication.setApplicationName("KonsoleManager")` / `setOrganizationName("kosame")`
- 仮の `QMainWindow` を表示（タイトル "KonsoleManager (skeleton)"）
- `app.exec()` の戻り値を返す

### 4. `src/konsole_manager/constants.py`

- `APP_NAME = "KonsoleManager"`
- `APP_ID = "io.kosame.KonsoleManager"`
- `KONSOLE_SERVICE_PREFIX = "org.kde.konsole-"`
- `DEFAULT_POLL_INTERVAL_MS = 1500`
- `MIN_POLL_INTERVAL_MS = 500`
- `MAX_POLL_INTERVAL_MS = 5000`

### 5. README.md（最低限）

- プロジェクト概要 1 段落
- 必要環境（Fedora KDE / Python 3.11+ / Konsole）
- インストール手順（`poetry install`）
- 起動方法（`poetry run konsole-manager`）

## 完了条件

- [ ] `poetry install` がエラーなく完了する
- [ ] `poetry run python -m konsole_manager` で空ウィンドウが表示される
- [ ] `poetry run ruff check src tests` が pass
- [ ] `poetry run mypy src` が pass
- [ ] `poetry run pytest` がテスト 0 件で pass（テストは後続タスクで追加）
- [ ] `.gitignore` に `__pycache__/`, `.venv/`, `*.pyc`, `dist/`, `.mypy_cache/`, `.ruff_cache/`, `.pytest_cache/` が含まれる

## 受け入れ条件（AC）

対応する仕様: 本タスクは基盤セットアップであり、ユーザー向け機能要件を持たない。下記は「セットアップが正しく完了したこと」を検証する AC。

### AC-T01-1: 正常系 — エントリポイント起動

- **Given**: 依存（Python 3.11、Qt6 ランタイム）が揃った Fedora KDE 環境
- **When**: `poetry install && poetry run python -m konsole_manager` を実行
- **Then**: タイトル "KonsoleManager (skeleton)" のウィンドウが表示され、ウィンドウを閉じるとプロセスが終了コード 0 で終了する

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| コマンド | string | `poetry run python -m konsole_manager` | カレントディレクトリは KonsoleManager ルート |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| プロセス終了コード | int | 0 | ウィンドウを閉じた場合 |
| stdout/stderr | string | （Qt 警告以外なし） | ERROR ログを出さない |

### AC-T01-2: 異常系 — Qt ライブラリ未インストール

- **Given**: PyQt6 がインストールされていない仮想環境
- **When**: `python -m konsole_manager` を実行
- **Then**: `ModuleNotFoundError: No module named 'PyQt6'` で即座に終了し、終了コードは非 0

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 環境 | env | PyQt6 未導入の venv | - |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 終了コード | int | 1 | ImportError 系 |
| stderr | string | `ModuleNotFoundError: No module named 'PyQt6'` | 例外メッセージ |

### AC-T01-3: 境界値 — エントリポイント `konsole-manager` コマンド

- **Given**: `poetry install` 完了後
- **When**: `poetry run konsole-manager` を実行（`python -m` 経由ではなくスクリプト経由）
- **Then**: `python -m konsole_manager` と同じ挙動になる（ウィンドウ表示・終了コード 0）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| コマンド | string | `poetry run konsole-manager` | pyproject.toml の `[tool.poetry.scripts]` 経由 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 終了コード | int | 0 | ウィンドウを閉じた場合 |

## テスト実装方針

> **適用除外**: T01 はプロジェクトセットアップ・設定変更が中心のため、テストファースト適用除外。代わりに以下を行う:

- AC-T01-1 / AC-T01-3 は手動で起動確認（README に記載）
- AC-T01-2 は将来的に CI のスモークテストに委ねる
- ただし `tests/unit/test_constants.py` を 1 つ作成し、`APP_NAME == "KonsoleManager"` を assert する（pytest が動くことの確認用）

## エラーハンドリング

- `app.py` の `main()` は `try` でラップせず、Qt の例外はそのまま伝搬させる（停止して気付ける状態を優先）
- 将来 `sys.excepthook` を導入する余地を残すが本タスクでは未実装

## 進捗ログ

<!-- agentが更新 -->
