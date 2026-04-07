# タスク: アクティビティ通知（モニタ設定 + デスクトップ通知）
ID: T09
Thread: konsole-manager-init
Agent: backend-specialist
状態: pending

## 概要

`setMonitorActivity(true)` を全セッションに設定し、Konsole から活動通知を受け取る。シグナルが届くなら直接バインド、届かないなら「`getAllDisplayedText` のハッシュ差分」をポーリングで検知する2段構え。検知時に `QSystemTrayIcon.showMessage` でデスクトップ通知を表示する。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/notify/__init__.py`
- 新規: `src/konsole_manager/notify/notifier.py`
- 新規: `src/konsole_manager/notify/activity_watcher.py`
- 修正: `src/konsole_manager/app.py`（Notifier・ActivityWatcher を起動）
- 修正: `src/konsole_manager/repositories/session_repository.py`（`enable_activity_monitoring` メソッド追加）

### 2. `Notifier`（`notifier.py`）

```python
class Notifier(QObject):
    def __init__(self, parent: QObject | None = None) -> None: ...

    def show(self, title: str, message: str, session_id: int | None = None) -> None:
        """システムトレイ通知を出す。
        トレイが利用不可の場合は logger.info にフォールバック。"""

    def is_available(self) -> bool: ...
```

実装ポイント:
- 内部に `QSystemTrayIcon` を保持、初回 `show` 時に `setVisible(True)`
- アイコンは `QStyle.StandardPixmap.SP_ComputerIcon` 等の標準アイコンを流用
- `messageClicked` シグナルから `notificationClicked = pyqtSignal(int)` を発火（session_id 付き）

### 3. `ActivityWatcher`（`activity_watcher.py`）

```python
class ActivityWatcher(QObject):
    activityDetected = pyqtSignal(int)   # session_id

    def __init__(
        self,
        repository: SessionRepository,
        notifier: Notifier,
        parent: QObject | None = None,
    ) -> None: ...

    def enable_for_all(self) -> None:
        """現在のセッション全てに setMonitorActivity(True) を呼ぶ。"""

    def on_window_changed(self, window: WindowInfo) -> None:
        """新規セッションが追加されたら自動でモニタリング ON。
        現状アクティブなセッション以外で活動検知された session_id について
        notifier.show を発火。"""
```

実装ロジック:
1. `repository.windowChanged` を購読
2. 新しい `WindowInfo` を受け取ったら、既知の session_id 集合と比較
3. **シグナルベース** （プローブで動作確認できた場合のみ）:
   - 各 `SessionProxy.activity` シグナルをバインド
   - 発火時に `activityDetected.emit(session_id)`
4. **ポーリングフォールバック**:
   - `WindowInfo.sessions` 内の各 session について `getAllDisplayedText(true)` を呼び、SHA256 ハッシュを計算
   - 前回ハッシュと異なり、かつそのセッションがアクティブでない場合に活動とみなす
5. `activityDetected` を受けて `notifier.show("Activity", f"{title}", session_id)`

### 4. `SessionRepository.enable_activity_monitoring(session_id: int) -> None`

- 内部で `SessionProxy(...).set_monitor_activity(True)` を呼ぶ
- 失敗時は `error` シグナル発火

### 5. アプリ統合（`app.py`）

```python
notifier = Notifier()
watcher = ActivityWatcher(repository=repository, notifier=notifier)
repository.windowChanged.connect(watcher.on_window_changed)
notifier.notificationClicked.connect(repository.set_current)
```

### 6. 通知の抑制ルール

- アクティブセッション（`current_session_id` と一致）の活動は通知しない
- ウィンドウがフォアグラウンドの場合の通知抑制は MVP では実装しない（将来検討）

## 完了条件

- [ ] `Notifier`・`ActivityWatcher` が定義され、ユニットテスト GREEN
- [ ] 実機検証: 別タブで `printf '\\a'` → トレイ通知が出る
- [ ] 通知をクリックするとそのタブに切り替わる
- [ ] mypy / ruff pass

## 受け入れ条件（AC）

### AC-T09-1: 正常系 — 非アクティブセッションの活動を検知

- **Given**: `WindowInfo` の current=1、ポーリング 1 回目で session 2 の `getAllDisplayedText` が `"prompt$ "`
- **When**: 2 回目に `"prompt$ ls\nfile.txt\n"` を返すよう変更して `on_window_changed` を呼ぶ
- **Then**: `activityDetected` が `2` を発火、`notifier.show` が呼ばれる

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| current_session_id | int | 1 | アクティブ |
| session 2 旧テキスト | str | `"prompt$ "` | |
| session 2 新テキスト | str | `"prompt$ ls\n..."` | hash 異なる |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| activityDetected | int | 2 | |
| notifier.show 呼び出し | call | (..., session_id=2) | 1 回 |

### AC-T09-2: 異常系 — アクティブセッションの活動は無視

- **Given**: current=1、session 1 のテキストが変化
- **When**: 2 回目の windowChanged
- **Then**: `activityDetected` は発火しない、`notifier.show` も呼ばれない

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| current_session_id | int | 1 | |
| 変化セッション | int | 1 | アクティブ |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| activityDetected | - | 発火しない | |

### AC-T09-3: 境界値 — トレイ非対応環境

- **Given**: `QSystemTrayIcon.isSystemTrayAvailable()` が False
- **When**: `notifier.show("t", "m")`
- **Then**: 例外を投げず、`logger.info` にフォールバックする、`notifier.is_available() == False`

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| トレイ可用性 | bool | False | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 例外 | - | なし | |
| ログ | str | "(fallback) t: m" | INFO レベル |

### AC-T09-4: 正常系 — 通知クリックでセッション切替

- **Given**: 通知が表示されている状態
- **When**: `notifier.notificationClicked.emit(2)`
- **Then**: `repository.set_current(2)` が呼ばれる

### AC-T09-5: 境界値 — 新規セッション追加時の自動モニタリング

- **Given**: 既知 session_ids = {1, 2}
- **When**: 新しい `WindowInfo` で sessions が `[1, 2, 3]` に増える
- **Then**: `repository.enable_activity_monitoring(3)` が呼ばれる、1 と 2 については呼ばれない

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 旧 session_ids | set | {1, 2} | |
| 新 session_ids | set | {1, 2, 3} | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| enable 呼び出し | call | (3,) | 1 回のみ |

## テスト実装方針

> **テストファースト必須**

- テスト種別: ユニット
- テストファイル: `tests/unit/test_activity_watcher.py`, `tests/unit/test_notifier.py`
- `Notifier` のトレイ部分は `QSystemTrayIcon` をモック
- `ActivityWatcher` は `repository` を `MagicMock(spec=SessionRepository)` で差し替え
- AC-T09-3 は `monkeypatch.setattr(QSystemTrayIcon, "isSystemTrayAvailable", lambda: False)`

## エラーハンドリング

- `set_monitor_activity` 失敗は警告ログのみ（通知機能を完全停止させない）
- `getAllDisplayedText` 失敗は当該セッションをハッシュ計算からスキップ
- `Notifier` のトレイ生成失敗は `is_available=False` で記録、以後は no-op

## 進捗ログ

<!-- agentが更新 -->
