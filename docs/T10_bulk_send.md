# タスク: 一括コマンド送信パネル（全/選択セッション宛 sendText）
ID: T10
Thread: konsole-manager-init
Agent: frontend-specialist
状態: pending

## 概要

T03 で作った `bulk_send_placeholder` を実装に置換する。テキスト入力＋ボタンで「選択中セッション」または「全セッション」に `sendText` を送る。失敗（read-only など）は失敗バナーで明示する。改行付き送信のオプションも持つ。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/ui/bulk_send_panel.py`
- 修正: `src/konsole_manager/ui/main_window.py`（プレースホルダを `BulkSendPanel` に置換）

### 2. `BulkSendPanel` クラス

```python
class BulkSendPanel(QWidget):
    sendRequested = pyqtSignal(list, str)   # session_ids, text

    def __init__(
        self,
        repository: SessionRepository,
        sidebar: SidebarView,
        parent: QWidget | None = None,
    ) -> None: ...
```

UI 構成:
- 上段: `QLineEdit`（プレースホルダ "command to send..."）
- 下段: 横並び 3 ボタン
  - `QPushButton("Send to Selected")` （`enabled = selection 1 件以上`）
  - `QPushButton("Send to All")`
  - `QPushButton("Cancel (Ctrl+C)")` — 全選択セッションに `\x03` を送信するショートカット
- 補助: `QCheckBox("append newline")` （デフォルト ON）

### 3. 送信ロジック

```python
def _on_send_selected(self) -> None:
    text = self._line_edit.text()
    if self._append_newline.isChecked():
        text += "\n"
    selected = self._sidebar.selected_session_ids()  # 新規メソッド
    if not selected:
        return
    self._send(selected, text)

def _on_send_all(self) -> None:
    text = self._line_edit.text()
    if self._append_newline.isChecked():
        text += "\n"
    window = self._repository.cached()
    if window is None:
        return
    ids = [s.session_id for s in window.sessions]
    self._send(ids, text)

def _send(self, ids: list[int], text: str) -> None:
    result = self._repository.send_text_to(ids, text)
    failed = [sid for sid, ok in result.items() if not ok]
    if failed:
        QToolTip.showText(
            self.mapToGlobal(self._line_edit.geometry().bottomLeft()),
            f"failed: {failed}",
            self,
            QRect(),
            3000,
        )
    else:
        self._line_edit.clear()
    self.sendRequested.emit(ids, text)
```

### 4. `SidebarView` への追加 API

- `selected_session_ids() -> list[int]`
- 内部的に `QListView.selectionModel().selectedIndexes()` から `SessionIdRole` を抽出

QListView の `selectionMode = ExtendedSelection` に変更（複数選択可）。

### 5. キーボードショートカット

- `Enter` キーで `Send to Selected`（フォーカスが LineEdit）
- `Ctrl+Enter` で `Send to All`
- `Ctrl+C` ボタンは選択セッションに `\x03` 送信

## 完了条件

- [ ] パネルが表示される
- [ ] 選択セッションへの送信が成功する（実機検証）
- [ ] 全セッションへの送信が成功する
- [ ] read-only セッションへの送信失敗が明示される
- [ ] mypy / ruff pass
- [ ] pytest-qt のコンポーネントテスト GREEN

## 受け入れ条件（AC）

### AC-T10-1: 正常系 — 選択セッションに送信

- **Given**: サイドバーで session 1 を選択中、リポジトリ `cached().sessions = [s1, s2]`
- **When**: LineEdit に `"ls"` を入力 → `Send to Selected` クリック
- **Then**: `repository.send_text_to([1], "ls\n")` が呼ばれ、戻り値 `{1: True}` で LineEdit がクリアされる

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 選択 | list[int] | [1] | |
| LineEdit | str | "ls" | |
| append_newline | bool | True | デフォルト |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| send_text_to 引数 | tuple | ([1], "ls\n") | |
| LineEdit 状態 | str | "" | クリア |

### AC-T10-2: 正常系 — 全セッションに送信

- **Given**: `cached().sessions = [s1, s2, s3]`、選択なし
- **When**: LineEdit "echo" → `Send to All` クリック
- **Then**: `send_text_to([1, 2, 3], "echo\n")` が呼ばれる

### AC-T10-3: 異常系 — 一部 read-only

- **Given**: `send_text_to` が `{1: True, 2: False}` を返す
- **When**: 上記操作
- **Then**: ツールチップ/バナーに "failed: [2]" が表示される、LineEdit はクリアされない

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| send_text_to 戻り値 | dict | `{1: True, 2: False}` | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| ツールチップ | str | "failed: [2]" | 表示 |
| LineEdit | str | "echo" | クリアされない |

### AC-T10-4: 境界値 — 空入力

- **Given**: LineEdit が空、append_newline=True
- **When**: `Send to Selected` クリック
- **Then**: `send_text_to([1], "\n")` が呼ばれる（空でも改行送信は許可、Enter キー連打用途）

### AC-T10-5: 境界値 — append_newline OFF

- **Given**: LineEdit "echo"、append_newline=False
- **When**: 送信
- **Then**: `send_text_to([1], "echo")` が呼ばれる（改行なし）

### AC-T10-6: 異常系 — 選択ゼロ件で Send to Selected

- **Given**: 選択なし
- **When**: `Send to Selected` クリック
- **Then**: `send_text_to` は呼ばれない、LineEdit は変化しない（ボタンが disabled でも可）

### AC-T10-7: 正常系 — Ctrl+C ボタン

- **Given**: session 1 を選択中
- **When**: `Cancel (Ctrl+C)` クリック
- **Then**: `send_text_to([1], "\x03")` が呼ばれる

## テスト実装方針

> **テストファースト必須**

- テスト種別: コンポーネント（pytest-qt）
- テストファイル: `tests/unit/test_bulk_send_panel.py`
- `SessionRepository` と `SidebarView` を `MagicMock` で差し替え
- `qtbot.keyClicks` で LineEdit 入力、`qtbot.mouseClick` でボタンクリック
- 上記 AC をすべて実装

## エラーハンドリング

- `repository.send_text_to` が例外を投げた場合（read-only 以外）はステータスバーに表示、LineEdit はクリアしない
- `cached() is None` のときは `Send to All` を no-op（ステータスバーに "no sessions" 表示）

## 進捗ログ

<!-- agentが更新 -->
