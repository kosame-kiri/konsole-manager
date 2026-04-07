# タスク: データモデル（SessionInfo / WindowInfo）
ID: T05
Thread: konsole-manager-init
Agent: backend-specialist
状態: pending

## 概要

UI 層と D-Bus 層の間でやり取りする値オブジェクトを定義する。dataclass（frozen）で実装し、状態（idle / running / monitoring）の判定ロジックも含める。`SessionRepository`（T06）が D-Bus からポーリングした結果をこのモデルに詰め直す。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/models/__init__.py`
- 新規: `src/konsole_manager/models/session_info.py`
- 新規: `src/konsole_manager/models/window_info.py`

### 2. `SessionState` enum（`session_info.py`）

```python
from enum import Enum

class SessionState(str, Enum):
    IDLE = "idle"           # foreground == shell
    RUNNING = "running"     # foreground != shell
    UNKNOWN = "unknown"     # 取得失敗
```

### 3. `SessionInfo` dataclass

```python
@dataclass(frozen=True, slots=True)
class SessionInfo:
    session_id: int
    title: str
    shell_pid: int
    foreground_pid: int
    state: SessionState
    is_active: bool             # Window.currentSession() と一致するか
    monitor_activity: bool
    monitor_silence: bool
    last_activity_at: datetime | None  # アクティビティ通知時刻

    @classmethod
    def derive_state(cls, shell_pid: int, foreground_pid: int) -> SessionState: ...
```

`derive_state` のロジック:
- `foreground_pid == 0` → `UNKNOWN`
- `foreground_pid == shell_pid` → `IDLE`
- それ以外 → `RUNNING`

### 4. `WindowInfo` dataclass

```python
@dataclass(frozen=True, slots=True)
class WindowInfo:
    service_name: str           # org.kde.konsole-1234
    window_path: str            # /Windows/1
    sessions: tuple[SessionInfo, ...]
    current_session_id: int
```

`tuple` を使う理由: frozen dataclass の hashable 性を保ち、Qt のモデル更新で identity 比較が安定する。

### 5. ヘルパ関数

`models/__init__.py` で公開:
```python
__all__ = ["SessionInfo", "SessionState", "WindowInfo"]
```

## 完了条件

- [ ] `SessionInfo`, `SessionState`, `WindowInfo` が定義されている
- [ ] `derive_state` の単体テストが GREEN
- [ ] mypy strict pass、ruff pass
- [ ] フローズンであることのテスト（属性代入で例外）

## 受け入れ条件（AC）

### AC-T05-1: 正常系 — IDLE 状態判定

- **Given**: `shell_pid=1234`, `foreground_pid=1234`
- **When**: `SessionInfo.derive_state(1234, 1234)`
- **Then**: `SessionState.IDLE`

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| shell_pid | int | 1234 | > 0 |
| foreground_pid | int | 1234 | shell と一致 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| state | SessionState | IDLE | |

### AC-T05-2: 正常系 — RUNNING 状態判定

- **Given**: `shell_pid=1234`, `foreground_pid=5678`
- **When**: `derive_state(1234, 5678)`
- **Then**: `SessionState.RUNNING`

### AC-T05-3: 異常系 — 取得失敗 (foreground=0)

- **Given**: `shell_pid=1234`, `foreground_pid=0`
- **When**: `derive_state(1234, 0)`
- **Then**: `SessionState.UNKNOWN`

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| foreground_pid | int | 0 | 取得失敗を表す |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| state | SessionState | UNKNOWN | |

### AC-T05-4: 境界値 — frozen であること

- **Given**: `SessionInfo` インスタンスを生成
- **When**: `info.title = "new"` を試みる
- **Then**: `dataclasses.FrozenInstanceError` が送出される

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 操作 | attr set | `info.title = "x"` | frozen=True |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 例外 | FrozenInstanceError | - | |

### AC-T05-5: 境界値 — `WindowInfo.sessions` は tuple

- **Given**: `WindowInfo(..., sessions=(s1, s2), ...)` を生成
- **When**: `type(info.sessions)` を確認
- **Then**: `tuple` であり `list` ではない

## テスト実装方針

> **テストファースト必須**

- テスト種別: ユニット
- テストファイル: `tests/unit/test_data_models.py`
- 上記 AC を `def test_ac_t05_N_...():` として実装
- `pytest.raises(FrozenInstanceError)` で AC-T05-4 を確認

## エラーハンドリング

- このタスクは純粋関数主体のため例外設計は最小限
- `derive_state` は不正な入力（負数等）でも `UNKNOWN` を返す（防御的）

## 進捗ログ

<!-- agentが更新 -->
