# タスク: KonsoleService（D-Bus サービス検出・接続）
ID: T04
Thread: konsole-manager-init
Agent: backend-specialist
状態: pending

## 概要

Konsole の D-Bus サービス検出・接続を担う最下層のラッパクラスを実装する。後続の `WindowProxy` / `SessionProxy` がここを通じて D-Bus 呼び出しを行う。テスタブルにするため `QDBusConnection` をコンストラクタ注入する。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/dbus/__init__.py`
- 新規: `src/konsole_manager/dbus/konsole_service.py`
- 新規: `src/konsole_manager/dbus/window_proxy.py`
- 新規: `src/konsole_manager/dbus/session_proxy.py`
- 新規: `src/konsole_manager/dbus/errors.py`

### 2. `errors.py`

```python
class KonsoleDBusError(Exception):
    """D-Bus 呼び出しが失敗したことを表す。"""
    def __init__(self, method: str, message: str) -> None: ...

class KonsoleNotRunningError(KonsoleDBusError):
    """Konsole サービスが見つからない場合。"""

class ReadOnlySessionError(KonsoleDBusError):
    """書き込み呼び出しが拒否された場合。"""
```

### 3. `KonsoleService`（`konsole_service.py`）

責務:
- D-Bus セッションバスから `org.kde.konsole-<PID>` プレフィックスのサービスを列挙
- 1 つを「アクティブサービス」として選択し保持
- `WindowProxy` ファクトリ関数を提供

API:
```python
class KonsoleService:
    def __init__(self, connection: QDBusConnection | None = None) -> None: ...

    def discover(self) -> list[str]:
        """利用可能な konsole サービス名のリストを返す。0 件なら空リスト。"""

    def connect_to(self, service_name: str) -> None:
        """指定サービスをアクティブとしてセットする。存在しなければ KonsoleNotRunningError。"""

    @property
    def active_service(self) -> str | None: ...

    def list_window_paths(self) -> list[str]:
        """active service の `/Windows/N` パスを introspect から抽出する。"""

    def window(self, path: str = "/Windows/1") -> WindowProxy:
        """WindowProxy インスタンスを返す。アクティブサービス未設定なら例外。"""
```

実装ポイント:
- `QDBusConnection.sessionBus()` をデフォルトに、テスト用に注入可能
- `QDBusConnection.interface().registeredServiceNames()` でサービス名一覧取得
- プレフィックスフィルタは `KONSOLE_SERVICE_PREFIX` 定数を使用
- introspect は `QDBusInterface(service, path, "org.freedesktop.DBus.Introspectable", conn).call("Introspect")` を使用し、戻り値の XML から `<node name="N"/>` を正規表現または ElementTree で抽出

### 4. `WindowProxy`（`window_proxy.py`）

責務: `/Windows/N` の `org.kde.konsole.Window` ラッパ

API:
```python
class WindowProxy:
    def __init__(self, connection: QDBusConnection, service: str, path: str) -> None: ...

    def session_count(self) -> int: ...
    def session_list(self) -> list[int]: ...   # QStringList を int[] に変換
    def current_session(self) -> int: ...
    def set_current_session(self, session_id: int) -> None: ...
    def new_session(self, profile: str | None = None, directory: str | None = None) -> int: ...
    def session(self, session_id: int) -> SessionProxy: ...
```

### 5. `SessionProxy`（`session_proxy.py`）

責務: `/Sessions/N` の `org.kde.konsole.Session` ラッパ

API:
```python
class SessionProxy:
    def __init__(self, connection: QDBusConnection, service: str, session_id: int) -> None: ...

    def title(self, role: int = 1) -> str: ...
    def set_title(self, role: int, title: str) -> None: ...
    def process_id(self) -> int: ...
    def foreground_process_id(self) -> int: ...
    def is_idle(self) -> bool:
        """foreground_process_id() == process_id() なら idle 扱い。
        Konsole の foregroundProcessId はシェル待機中に shell pid を返すため、
        厳密には fg_pid == shell_pid のときアイドル。"""

    def send_text(self, text: str) -> None: ...     # 失敗時 ReadOnlySessionError
    def run_command(self, command: str) -> None: ...
    def get_all_displayed_text(self, remove_trailing: bool = False) -> str: ...
    def set_monitor_activity(self, enabled: bool) -> None: ...
    def set_monitor_silence(self, enabled: bool) -> None: ...
```

### 6. 共通の D-Bus 呼び出しヘルパ

```python
def _call(iface: QDBusInterface, method: str, *args: Any) -> Any:
    reply = iface.call(method, *args)
    qreply = QDBusReply(reply)
    if not qreply.isValid():
        err = qreply.error()
        raise KonsoleDBusError(method, f"{err.name()}: {err.message()}")
    return qreply.value()
```

`send_text` は `ReadOnlySessionError` を別途投げ分ける（エラー名 `org.kde.konsole.Session.ReadOnly` を含む場合）。

## 完了条件

- [ ] 4 ファイル（`konsole_service.py`, `window_proxy.py`, `session_proxy.py`, `errors.py`）が作成されている
- [ ] mypy strict 通過
- [ ] ruff 通過
- [ ] ユニットテストが GREEN（モック使用、実機 D-Bus 不要）

## 受け入れ条件（AC）

### AC-T04-1: 正常系 — サービス検出

- **Given**: `QDBusConnection` のモックが `["org.kde.konsole-1234", "org.freedesktop.DBus", "org.kde.konsole-5678"]` を返すよう設定
- **When**: `KonsoleService(connection=mock).discover()` を呼ぶ
- **Then**: `["org.kde.konsole-1234", "org.kde.konsole-5678"]` が返る（順序保証）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| registeredServiceNames | list[str] | 上記 | プレフィックス混在 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 戻り値 | list[str] | konsole 2 件のみ | 文字列ソートは行わない（バス順） |

### AC-T04-2: 異常系 — Konsole 未起動

- **Given**: モックが konsole プレフィックスを 1 つも返さない
- **When**: `KonsoleService(...).connect_to("org.kde.konsole-9999")` を呼ぶ
- **Then**: `KonsoleNotRunningError` が送出される

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 接続対象 | str | `"org.kde.konsole-9999"` | discover に含まれない |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 例外 | KonsoleNotRunningError | message に service 名 | active_service は None のまま |

### AC-T04-3: 境界値 — 書き込み拒否

- **Given**: モック `QDBusInterface.call("sendText", "x")` がエラー名 `org.kde.konsole.Session.ReadOnly` を返す
- **When**: `SessionProxy.send_text("x")` を呼ぶ
- **Then**: `ReadOnlySessionError` が送出される（汎用 `KonsoleDBusError` ではない）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 呼び出し | string | `sendText("x")` | read-only セッション |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 例外型 | type | `ReadOnlySessionError` | `KonsoleDBusError` のサブクラス |

### AC-T04-4: 正常系 — `is_idle` 判定

- **Given**: モック `process_id() = 1234`、`foreground_process_id() = 1234`
- **When**: `SessionProxy.is_idle()`
- **Then**: `True`

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| process_id | int | 1234 | shell PID |
| foreground_process_id | int | 1234 | アイドル時 = shell PID |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| is_idle | bool | True | |

### AC-T04-5: 異常系 — `is_idle` 実行中判定

- **Given**: モック `process_id() = 1234`、`foreground_process_id() = 5678`
- **When**: `is_idle()`
- **Then**: `False`

## テスト実装方針

> **テストファースト必須**

- テスト種別: ユニット（モック）
- テストファイル: `tests/unit/test_konsole_service.py`, `tests/unit/test_session_proxy.py`
- `QDBusConnection` / `QDBusInterface` を `unittest.mock.MagicMock` で差し替え
- 上記 AC をすべて `def test_ac_t04_N_...():` として実装

## エラーハンドリング

- すべての D-Bus 呼び出しで `QDBusReply.isValid()` を確認
- 失敗時は `KonsoleDBusError` 系を必ず投げる（戻り値で誤魔化さない）
- ログには `logger.warning("dbus call failed: %s", method, exc_info=True)`

## 進捗ログ

<!-- agentが更新 -->
