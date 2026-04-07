# タスク: セッション一覧サイドバー UI（QListView）
ID: T07
Thread: konsole-manager-init
Agent: frontend-specialist
状態: pending

## 概要

T03 で作ったプレースホルダ（`sidebar_list`）を本物の `QListView` + `QAbstractListModel` に置き換える。`SessionRepository`（T06）の `windowChanged` シグナルを購読し、`SessionInfo` の一覧を表示する。クリックで Konsole 側の current session を切り替える。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/ui/session_list_model.py`
- 新規: `src/konsole_manager/ui/sidebar_view.py`
- 修正: `src/konsole_manager/ui/main_window.py`（プレースホルダを `SidebarView` に置換）
- 修正: `src/konsole_manager/app.py`（`SessionRepository` を構築して `MainWindow` に注入）

### 2. `SessionListModel`（`session_list_model.py`）

```python
class SessionListModel(QAbstractListModel):
    SessionIdRole = Qt.ItemDataRole.UserRole + 1
    StateRole = Qt.ItemDataRole.UserRole + 2
    IsActiveRole = Qt.ItemDataRole.UserRole + 3

    def __init__(self, parent: QObject | None = None) -> None: ...

    def rowCount(self, parent: QModelIndex = ...) -> int: ...

    def data(self, index: QModelIndex, role: int = ...) -> Any:
        # DisplayRole → title
        # DecorationRole → state に応じたアイコン
        # SessionIdRole → session_id
        # StateRole → SessionState 文字列
        # IsActiveRole → bool

    def setWindow(self, window: WindowInfo) -> None:
        """新しい WindowInfo を受け取り、必要に応じて beginResetModel/endResetModel を呼ぶ。
        既存セッションと session_id が完全一致する場合は dataChanged で部分更新（チラつき防止）。"""
```

差分更新ロジック:
- 旧 `sessions` の `tuple(session_id, ...)` と新 `sessions` の同列を比較
- 完全一致 → `dataChanged(top, bottom, [DisplayRole, DecorationRole, StateRole, IsActiveRole])`
- 不一致 → `beginResetModel` + `endResetModel`

### 3. `SidebarView`（`sidebar_view.py`）

```python
class SidebarView(QWidget):
    sessionActivated = pyqtSignal(int)   # クリックされた session_id

    def __init__(self, repository: SessionRepository, parent: QWidget | None = None) -> None: ...
```

構成:
- `QVBoxLayout`
  - 上: 接続状態ラベル `QLabel("● connected to konsole-1234")` （色は state により変化）
  - 中: `QListView`（model=`SessionListModel`）
- シグナル接続:
  - `repository.windowChanged.connect(self._on_window_changed)`
  - `repository.error.connect(self._on_error)`
  - `list_view.clicked.connect(self._on_clicked)`
- `_on_clicked(index)`:
  - `session_id = index.data(SessionListModel.SessionIdRole)`
  - `self.sessionActivated.emit(session_id)`
  - `repository.set_current(session_id)`

### 4. アイコン戦略

- 簡易: ユニコード絵文字を `DecorationRole` 用 `QPixmap` に変換するのは過剰
- 採用: `Qt.ItemDataRole.DecorationRole` で `QColor` ベースの `QPixmap`（10x10）を返す
  - IDLE → ライトグレー
  - RUNNING → グリーン（明）
  - UNKNOWN → 赤
- アクティブセッションは `font.setBold(True)` を `FontRole` で返す

### 5. `MainWindow` の修正

- コンストラクタ引数に `repository: SessionRepository` を追加
- プレースホルダを `SidebarView(repository, self)` に差し替え
- ステータスバー: `repository.error` をバインドして 5 秒表示
- `app.py`:
  ```python
  service = KonsoleService()
  repository = SessionRepository(service)
  window = MainWindow(repository=repository)
  window.show()
  repository.refresh()  # 初回ロード
  ```

## 完了条件

- [ ] サイドバーに Konsole のセッションがリスト表示される
- [ ] アイテムクリックで Konsole のフォーカスタブが変わる（実機検証）
- [ ] アイドル/実行中の色分けが見える（ただし状態更新は T08 で自動化）
- [ ] mypy / ruff pass
- [ ] pytest-qt のコンポーネントテストが GREEN

## 受け入れ条件（AC）

### AC-T07-1: 正常系 — windowChanged で表示更新

- **Given**: `SessionRepository` のモック、`SidebarView` 構築済み
- **When**: モックリポジトリが `windowChanged.emit(WindowInfo(sessions=(s1, s2), ...))` を発火
- **Then**: `QListView` の rowCount が 2 になり、各行の DisplayRole が `s1.title`, `s2.title`

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| sessions | tuple | 長さ 2 | s1.title="bash", s2.title="vim" |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| rowCount | int | 2 | |
| row 0 DisplayRole | str | "bash" | |

### AC-T07-2: 正常系 — クリックで sessionActivated 発火

- **Given**: 上記の状態
- **When**: 行 0 をクリック（`qtbot.mouseClick`）
- **Then**: `sessionActivated` シグナルが `s1.session_id` を運んで発火、`repository.set_current(s1.session_id)` が呼ばれる

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| クリック対象 | row | 0 | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| sessionActivated 発火 | int | s1.session_id | |
| set_current 呼び出し | call | (s1.session_id,) | 1 回 |

### AC-T07-3: 異常系 — error シグナルでステータスバー更新

- **Given**: `MainWindow` 構築済み
- **When**: `repository.error.emit("Konsole not running")`
- **Then**: ステータスバーに "Konsole not running" が表示される

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| error 内容 | str | "Konsole not running" | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| ステータスバー文字列 | str | "Konsole not running" | 5 秒以内 |

### AC-T07-4: 境界値 — 0 セッション

- **Given**: `WindowInfo(sessions=(), current_session_id=0)`
- **When**: `windowChanged` 発火
- **Then**: rowCount が 0、QListView は空表示でクラッシュしない

### AC-T07-5: 境界値 — 差分更新（チラつき防止）

- **Given**: 既存に [s1, s2] が表示済み
- **When**: 新しい `WindowInfo` の sessions が `[s1', s2']`（同 session_id, タイトルだけ変化）
- **Then**: `beginResetModel` は呼ばれず、`dataChanged` のみ発火する

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 旧 sessions | tuple | session_id [1, 2] | |
| 新 sessions | tuple | session_id [1, 2] | title 変化 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| dataChanged 発火 | bool | True | |
| beginResetModel 発火 | bool | False | |

## テスト実装方針

> **テストファースト必須**

- テスト種別: コンポーネント（pytest-qt）
- テストファイル: `tests/unit/test_session_list_model.py`, `tests/unit/test_sidebar_view.py`
- `qtbot.waitSignal` で `sessionActivated` 確認
- `qtbot.mouseClick` でクリックシミュレート
- リポジトリは `MagicMock(spec=SessionRepository)` で差し替え

## エラーハンドリング

- model 更新中の例外は親に伝搬させる（隠蔽しない）
- view クリック時に `set_current` が例外を投げた場合はステータスバーに表示

## 進捗ログ

<!-- agentが更新 -->
