# タスク: アプリ骨格（QApplication + メインウィンドウ + サイドバー枠）
ID: T03
Thread: konsole-manager-init
Agent: frontend-specialist
状態: pending

## 概要

T01 で作った空ウィンドウを「サイドバー型アプリ」の見た目にリプレースする。実データはまだ流さず、レイアウト・ウィンドウサイズ・終了処理だけを整える。後続の T07（サイドバー）・T10（送信パネル）が差し込めるプレースホルダを用意する。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/ui/main_window.py`
- 新規: `src/konsole_manager/ui/__init__.py`
- 修正: `src/konsole_manager/app.py`（`MainWindow` をインポートして表示）

### 2. `MainWindow` クラス（`ui/main_window.py`）

- `class MainWindow(QMainWindow)`
- コンストラクタ:
  - `setWindowTitle("KonsoleManager")`
  - `resize(320, 720)` — サイドバー型として縦長
  - `setMinimumSize(280, 400)`
- 中央ウィジェット: `QWidget` に `QVBoxLayout`
- レイアウト構成（上から）:
  1. ヘッダー領域: `QLabel("Konsole Sessions")`、フォント太字
  2. メインリスト領域: `QListView` のプレースホルダ（中身は空、`setObjectName("sidebar_list")`）
  3. 送信パネル領域: `QWidget(objectName="bulk_send_placeholder")`（高さ 80px、後続タスクで中身入れ替え）
  4. ステータスバー: `QStatusBar` を `setStatusBar` で設定し `showMessage("disconnected", 0)`

### 3. ウィンドウ設定の永続化

- `QSettings` を使用してウィンドウ位置・サイズを保存・復元
- `closeEvent` で `settings.setValue("geometry", self.saveGeometry())`
- `__init__` で `restoreGeometry` を試みる（無ければスキップ）

### 4. ダーク/ライト追従

- 明示的なスタイルシートは設定しない（KDE のグローバルテーマに従う）
- ただし `QListView` の余白だけ最小限調整（`setSpacing(2)`）

### 5. `app.py` の更新

```python
def main() -> int:
    app = QApplication(sys.argv)
    app.setApplicationName(APP_NAME)
    app.setOrganizationName("kosame")
    app.setApplicationDisplayName(APP_NAME)
    window = MainWindow()
    window.show()
    return app.exec()
```

### 6. ドックウィジェット運用は将来検討

- 「KDE デスクトップにドッキング」する機能（X11 strut hint 等）は MVP では実装しない
- README に「将来的に X11 strut で常時表示パネル化を検討」と注記

## 完了条件

- [ ] `poetry run python -m konsole_manager` でサイドバー枠付きのウィンドウが表示される
- [ ] ウィンドウ位置・サイズが終了時に保存され、次回起動時に復元される
- [ ] ステータスバーに "disconnected" と表示される
- [ ] `ruff` / `mypy` pass
- [ ] `tests/unit/test_main_window.py` を追加し、`pytest-qt` の `qtbot` で `MainWindow` を生成・タイトル assert ができる

## 受け入れ条件（AC）

### AC-T03-1: 正常系 — ウィンドウ表示と位置復元

- **Given**: 初回起動後にウィンドウを (100, 100) に移動して終了した状態
- **When**: 再度 `python -m konsole_manager` を起動
- **Then**: ウィンドウが前回終了時の位置・サイズで開く

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| QSettings 値 | bytes | 前回 saveGeometry の出力 | 有効な geometry blob |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| ウィンドウ位置 | QPoint | (100, 100) | 復元後 |

### AC-T03-2: 異常系 — QSettings 不正値

- **Given**: `QSettings` の `geometry` キーに不正なバイト列が入っている
- **When**: 起動
- **Then**: クラッシュせずデフォルトサイズ (320x720) で表示される

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| QSettings.geometry | bytes | b"garbage" | 無効 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| ウィンドウ表示 | bool | True | デフォルトサイズで起動 |

### AC-T03-3: 境界値 — 最小ウィンドウサイズ

- **Given**: ウィンドウが表示されている
- **When**: ユーザーが幅を 100px までドラッグして縮める
- **Then**: 280px 未満には縮まない（minimumSize で阻止）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| リサイズ要求 | int (px) | 100 | minimumWidth=280 未満 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 実際の幅 | int | 280 | minimumWidth に丸められる |

## テスト実装方針

> **テストファースト必須**

- テスト種別: コンポーネント（pytest-qt）
- テストファイル: `tests/unit/test_main_window.py`
- 上記 AC を `it('AC-T03-N: ...')` 相当の `def test_ac_t03_N_...():` として実装
  - AC-T03-1: `qtbot` で 2 度起動し、`saveGeometry` → `restoreGeometry` の往復を確認
  - AC-T03-2: `QSettings` をモックして garbage を返し、例外なく構築できることを assert
  - AC-T03-3: `window.resize(100, 400)` 後の `window.width()` が `>= 280` であることを確認

## エラーハンドリング

- `restoreGeometry` の失敗（戻り値 False）はログのみで継続
- `closeEvent` の `setValue` 失敗は警告ログ、終了は妨げない

## 進捗ログ

<!-- agentが更新 -->
