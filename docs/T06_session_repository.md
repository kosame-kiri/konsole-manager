# タスク: SessionRepository（一覧取得・状態同期）
ID: T06
Thread: konsole-manager-init
Agent: backend-specialist
状態: pending

## 概要

`KonsoleService` / `WindowProxy` / `SessionProxy`（T04）と `WindowInfo` / `SessionInfo`（T05）をつなぎ、UI 層に「現在のセッション一覧」を提供するリポジトリを作る。Qt シグナル `windowChanged(WindowInfo)` を発火して UI に通知する。状態取得は `refresh()` メソッドで明示的に行う設計（自動ポーリングは T08 が担う）。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/repositories/__init__.py`
- 新規: `src/konsole_manager/repositories/session_repository.py`

### 2. クラス設計

```python
class SessionRepository(QObject):
    windowChanged = pyqtSignal(object)   # WindowInfo を流す
    error = pyqtSignal(str)              # エラーメッセージ

    def __init__(self, service: KonsoleService, parent: QObject | None = None) -> None: ...

    def refresh(self) -> WindowInfo | None:
        """1 度だけ D-Bus からポーリングして WindowInfo を返す。
        失敗した場合は error シグナルを発火して None を返す。"""

    def send_text_to(self, session_ids: Iterable[int], text: str) -> dict[int, bool]:
        """指定セッションに sendText を実行。各 session_id に対する成否 dict を返す。
        ReadOnlySessionError は False に変換、それ以外の例外は伝搬。"""

    def set_current(self, session_id: int) -> None:
        """Konsole 側のアクティブタブを切り替える。"""

    def create_session(self, profile: str | None = None, directory: str | None = None) -> int:
        """新規セッションを作成し、生成された session_id を返す。"""

    def cached(self) -> WindowInfo | None:
        """最後に取得した WindowInfo を返す（refresh せず）。"""
```

### 3. `refresh()` の実装フロー

1. `service.discover()` → 0 件なら `error.emit("Konsole not running")` → return None
2. `active_service` 未設定なら先頭を `connect_to`
3. `service.list_window_paths()` の先頭を採用
4. `WindowProxy.session_list()` で session_id 一覧取得
5. 各 session_id に対し `SessionProxy` を生成、以下を取得して `SessionInfo` を構築:
   - `title(1)` → title
   - `process_id()` → shell_pid
   - `foreground_process_id()` → foreground_pid
   - `derive_state(shell_pid, foreground_pid)` → state
6. `current_session_id` を取得
7. `WindowInfo` を組み立てて `_cache` に保存
8. `windowChanged.emit(window_info)`

### 4. エラー戦略

- 個別 session の取得失敗（例: セッションが取得中に閉じられた）はその session を除外して継続
- 全部失敗したら error シグナル発火
- 例外は `KonsoleDBusError` のみキャッチ、それ以外は伝搬

### 5. `send_text_to` の戻り値

```python
{12: True, 13: False, 14: True}  # 13 は read-only で失敗
```

UI 層がこの dict を受けて、失敗した session id に対してエラーバナーを出す。

## 完了条件

- [ ] `SessionRepository` が定義され、上記 API がすべて実装されている
- [ ] mypy strict pass
- [ ] ユニットテスト GREEN（モック使用）
- [ ] `windowChanged` シグナルが正しく `WindowInfo` を運ぶことが pytest-qt で確認できる

## 受け入れ条件（AC）

### AC-T06-1: 正常系 — refresh が WindowInfo を返す

- **Given**: モック `KonsoleService.discover() = ["org.kde.konsole-1234"]`, `session_list() = [1, 2]`, 各 SessionProxy が valid な値を返す
- **When**: `repo.refresh()`
- **Then**: 戻り値が `WindowInfo` で `len(sessions) == 2`、`windowChanged` シグナルが 1 度発火し同じ `WindowInfo` を運ぶ

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| session_list | list[int] | [1, 2] | |
| process_id (s1) | int | 1234 | |
| foreground_process_id (s1) | int | 1234 | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 戻り値.sessions | tuple | 長さ 2 | |
| windowChanged 発火回数 | int | 1 | |

### AC-T06-2: 異常系 — Konsole 未起動

- **Given**: `discover()` が空配列
- **When**: `repo.refresh()`
- **Then**: 戻り値が `None`、`error` シグナルが文字列 `"Konsole not running"` を運ぶ

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| discover() | list[str] | [] | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 戻り値 | None | - | |
| error 発火内容 | str | "Konsole not running" | |

### AC-T06-3: 異常系 — 1 セッションのみ取得失敗

- **Given**: session_list = [1, 2]、session 2 の `title(1)` が `KonsoleDBusError` を投げる
- **When**: `refresh()`
- **Then**: 戻り値の `sessions` 長さは 1（session 1 のみ）、エラーは `error` シグナルではなくログで処理（continue）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| session_list | list[int] | [1, 2] | |
| session 2 取得 | exception | KonsoleDBusError | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| sessions 長さ | int | 1 | session 1 のみ含む |
| error 発火 | bool | False | |

### AC-T06-4: 正常系 — send_text_to 成功

- **Given**: session_ids=[1, 2]、両セッション writable
- **When**: `repo.send_text_to([1, 2], "ls\n")`
- **Then**: `{1: True, 2: True}` が返る

### AC-T06-5: 境界値 — send_text_to 部分失敗

- **Given**: session 1 writable、session 2 が `ReadOnlySessionError` を投げる
- **When**: `repo.send_text_to([1, 2], "ls\n")`
- **Then**: `{1: True, 2: False}` が返る、例外は伝搬しない

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| session_ids | list[int] | [1, 2] | |
| session 2 sendText | exception | ReadOnlySessionError | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 戻り値 | dict | `{1: True, 2: False}` | |

## テスト実装方針

> **テストファースト必須**

- テスト種別: ユニット
- テストファイル: `tests/unit/test_session_repository.py`
- pytest-qt の `qtbot.waitSignal(repo.windowChanged)` を使ってシグナル発火を確認
- `KonsoleService` / `WindowProxy` / `SessionProxy` を `MagicMock` で差し替え
- 上記 AC をすべて実装

## エラーハンドリング

- 個別セッション取得失敗 → ログ警告 + skip
- 全体失敗 → error シグナル発火 + None 返却
- `send_text_to` の `ReadOnlySessionError` → False 変換、ログ info

## 進捗ログ

<!-- agentが更新 -->
