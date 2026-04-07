# タスク: 実行状態インジケーター（foregroundProcessId ポーリング）
ID: T08
Thread: konsole-manager-init
Agent: backend-specialist
状態: pending

## 概要

`SessionRepository.refresh()` を一定間隔で呼び出し、実行中/アイドル状態を自動更新する仕組みを作る。`QTimer` ベースの再利用可能なポーラーを `utils/poller.py` に実装し、`MainWindow` 起動時にスタートする。間隔は `QSettings` で永続化可能。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/utils/__init__.py`
- 新規: `src/konsole_manager/utils/poller.py`
- 修正: `src/konsole_manager/app.py`（ポーラーを起動）
- 修正: `src/konsole_manager/ui/main_window.py`（ポーラーの参照を保持し close 時に停止）

### 2. `Poller` クラス

```python
class Poller(QObject):
    def __init__(
        self,
        callback: Callable[[], None],
        interval_ms: int = DEFAULT_POLL_INTERVAL_MS,
        parent: QObject | None = None,
    ) -> None: ...

    def start(self) -> None: ...
    def stop(self) -> None: ...
    def set_interval(self, interval_ms: int) -> None:
        """MIN/MAX クランプを適用してインターバル変更。
        実行中の場合は次回の発火から新間隔を適用。"""

    @property
    def is_running(self) -> bool: ...
    @property
    def interval_ms(self) -> int: ...
```

実装ポイント:
- 内部に `QTimer`、`timeout` を `callback` に接続
- `set_interval` は `max(MIN_POLL_INTERVAL_MS, min(MAX_POLL_INTERVAL_MS, interval_ms))` でクランプ
- `start` 時に `_timer.setInterval(self._interval_ms)` してから `_timer.start()`

### 3. `app.py` でのワイヤリング

```python
def main() -> int:
    app = QApplication(sys.argv)
    ...
    service = KonsoleService()
    repository = SessionRepository(service)
    window = MainWindow(repository=repository)

    settings = QSettings()
    interval = int(settings.value("poll_interval_ms", DEFAULT_POLL_INTERVAL_MS))

    poller = Poller(callback=repository.refresh, interval_ms=interval)
    window.set_poller(poller)
    poller.start()
    repository.refresh()  # 即時 1 回

    window.show()
    return app.exec()
```

### 4. `MainWindow.set_poller(poller)` / `closeEvent`

- `set_poller` は参照保持のみ
- `closeEvent` で `poller.stop()` を呼ぶ
- `closeEvent` で `QSettings.setValue("poll_interval_ms", poller.interval_ms)`

### 5. ステータスバー表示

- ステータスバー右側に `QLabel("⟳ 1.5s")` を追加
- ポーラーの `interval_ms` を反映
- 後続タスク（T09 通知設定 UI）からこのラベルを書き換え可能にする

### 6. シグナル併用方針

- T02 のプローブで「`finished` シグナルが届く」と判明した場合、追加で `SessionProxy.finished` を `repository.refresh` にバインドする実装を **オプションで** 追加
- 届かない場合はこのバインドを行わず、ポーリングのみ
- どちらにするかは `dbus_probe_report.md` の結果を参照して判断

## 完了条件

- [ ] `Poller` クラスが定義され、ユニットテスト GREEN
- [ ] アプリ起動後、Konsole で `sleep 5 && echo done` を実行するとサイドバーの色が緑→灰に変わる（実機検証）
- [ ] ウィンドウを閉じるとポーリングが停止する
- [ ] `QSettings` でポーリング間隔が永続化される
- [ ] mypy / ruff pass

## 受け入れ条件（AC）

### AC-T08-1: 正常系 — Poller が一定間隔で callback を呼ぶ

- **Given**: `mock_callback = MagicMock()`、`poller = Poller(mock_callback, interval_ms=500)`
- **When**: `poller.start()` 後に `qtbot.wait(1600)`
- **Then**: `mock_callback.call_count` が 3 ± 1 回（500ms × 3）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| interval_ms | int | 500 | MIN 以上 |
| 待機時間 | int (ms) | 1600 | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| call_count | int | 3 ± 1 | |

### AC-T08-2: 正常系 — stop で発火停止

- **Given**: 動作中の Poller
- **When**: `poller.stop()` 後 `qtbot.wait(1500)`
- **Then**: stop 後に `mock_callback` が呼ばれない（call_count が増えない）

### AC-T08-3: 境界値 — interval 下限クランプ

- **Given**: 新規 Poller
- **When**: `poller.set_interval(100)` を呼ぶ（MIN=500 未満）
- **Then**: `poller.interval_ms` が 500 になる（クランプ）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 要求 interval | int | 100 | < MIN_POLL_INTERVAL_MS |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| interval_ms | int | 500 | MIN にクランプ |

### AC-T08-4: 境界値 — interval 上限クランプ

- **Given**: 新規 Poller
- **When**: `poller.set_interval(99999)` を呼ぶ
- **Then**: `interval_ms == 5000`

### AC-T08-5: 異常系 — callback 例外時に停止しない

- **Given**: 例外を投げる callback
- **When**: `poller.start()` 後に発火、callback が例外を投げる
- **Then**: ポーラーは継続して次の発火を試みる（例外はログに記録、`is_running == True`）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| callback | callable | `raise RuntimeError` | 毎回失敗 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| is_running | bool | True | 停止しない |
| call_count | int | ≥ 2 | 継続発火 |

### AC-T08-6: 正常系 — 状態変化が UI に反映

- **Given**: 統合テスト。`SessionRepository` モックが 1 回目 `RUNNING`、2 回目 `IDLE` を返すよう設定
- **When**: poller が 2 回 refresh
- **Then**: `SessionListModel` の row 0 の `StateRole` が `RUNNING` → `IDLE` に変化

## テスト実装方針

> **テストファースト必須**

- テスト種別: ユニット（Poller 単体）+ 統合（Poller + Repository）
- テストファイル: `tests/unit/test_poller.py`
- pytest-qt の `qtbot.wait` でタイミング制御
- AC-T08-5 は callback の `side_effect=RuntimeError` で実現
- AC-T08-6 は `MagicMock(side_effect=[window_running, window_idle])` で実現

## エラーハンドリング

- callback 例外は try/except でキャッチして `logger.exception` 後、タイマーは継続
- `set_interval(0)` などの不正値はクランプ後ログ警告

## 進捗ログ

<!-- agentが更新 -->
