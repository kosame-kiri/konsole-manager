# AI開発コンテキスト
Thread: konsole-manager-init
最終更新: 2026-04-07 00:00

## プロジェクト概要

KDE Konsole を D-Bus 経由で外部制御する軽量サイドバー型リモコンアプリ。Electron 製の `claudinal` を置き換え、Konsole 自体にターミナル処理を任せることでメモリ使用量を最小化する（Dota2 等のゲームと共存可能にすることが主目的）。

## 設計思想

- **「リモコン」原則**: KonsoleManager は擬似端末（PTY）を持たない。出力描画も入力エコーもしない。すべて Konsole 側に委ねる
- **薄い状態管理**: D-Bus がソース・オブ・トゥルース。アプリ側の状態はキャッシュにすぎず、ポーリング/シグナルで再同期する
- **2段構えポーリング**: D-Bus シグナル（`finished`、`bellRequest`、`activity` 等）が実機で到達するなら採用、欠落時はポーリングにフォールバック
- **読み取り専用 UI 拒否対応**: `sendText` / `runCommand` は read-only セッションでは拒否されるため、UI で送信失敗を明示する

## 実行方式

サブエージェント並列＋順次（実装フェーズ依存）。
- T01〜T03 は順次（基盤・依存性に直列依存）
- T04・T05 は並列可（D-Bus ラッパとモデル層、独立）
- T06〜T10 は順次（UI とロジックの段階的組み立て）
- T11 はテスト・E2E 検証（最終）

## タスク一覧

| ID | タスク名 | 並列 | Agent | 依存 | 状態 | ファイル |
|----|---------|------|-------|------|------|----------|
| T01 | プロジェクトセットアップ（Poetry + PyQt6） | ❌ | cli-builder | - | pending | T01_setup.md |
| T02 | D-Bus 接続確認スクリプト & 実機検証 | ❌ | backend-specialist | T01 | pending | T02_dbus_probe.md |
| T03 | アプリ骨格（QApplication + メインウィンドウ + サイドバー枠） | ❌ | frontend-specialist | T01 | pending | T03_app_skeleton.md |
| T04 | KonsoleService（D-Bus サービス検出・接続） | ✅ | backend-specialist | T02 | pending | T04_konsole_service.md |
| T05 | データモデル（SessionInfo / WindowInfo） | ✅ | backend-specialist | T01 | pending | T05_data_models.md |
| T06 | SessionRepository（一覧取得・状態同期） | ❌ | backend-specialist | T04, T05 | pending | T06_session_repository.md |
| T07 | セッション一覧サイドバー UI（QListView） | ❌ | frontend-specialist | T03, T06 | pending | T07_sidebar_view.md |
| T08 | 実行状態インジケーター（foregroundProcessId ポーリング） | ❌ | backend-specialist | T06, T07 | pending | T08_running_indicator.md |
| T09 | アクティビティ通知（モニタ設定 + デスクトップ通知） | ❌ | backend-specialist | T06, T08 | pending | T09_activity_notify.md |
| T10 | 一括コマンド送信パネル（全/選択セッション宛 sendText） | ❌ | frontend-specialist | T07, T06 | pending | T10_bulk_send.md |
| T11 | 新規セッション作成ダイアログ（プロファイル/ディレクトリ） | ❌ | frontend-specialist | T07, T06 | pending | T11_new_session.md |
| T12 | E2E 動作検証 & ドキュメント整備 | ❌ | backend-specialist | T07-T11 | pending | T12_e2e_docs.md |

## 依存関係図

```
T01 ──┬─→ T02 ─→ T04 ─┐
      │                ├─→ T06 ─┬─→ T07 ─┬─→ T08 ─→ T09
      ├─→ T03 ─────────┘        │        │
      │                          │        ├─→ T10
      └─→ T05 ──────────────────┘        └─→ T11
                                                │
                                                ↓
                                              T12
```

## 技術仕様

### 技術スタック

- 言語: Python 3.11+
- 依存管理: Poetry（pyproject.toml）
- UI フレームワーク: PyQt6（PySide6 でも代替可だが PyQt6 を採用。QtDBus が同梱されており D-Bus 直結が容易）
- D-Bus バインディング: **QtDBus**（PyQt6.QtDBus）を第一選択。理由は Qt イベントループとの統合・シグナル接続の容易さ。`dbus-python` は補助的に検証スクリプトでのみ使用
- 通知: 第一選択 `QSystemTrayIcon.showMessage()`（追加依存なし）。フォールバック: `notify2`
- ロギング: 標準 `logging`、`~/.local/state/konsole-manager/konsole-manager.log`
- 設定保存: `QSettings`（KDE config 互換）

### ディレクトリ構成（予定）

```
KonsoleManager/
├── pyproject.toml
├── README.md
├── docs/
│   ├── context.md
│   ├── T01_setup.md ... T12_e2e_docs.md
│   └── specs/                          # 後続フェーズで作成
├── src/
│   └── konsole_manager/
│       ├── __init__.py
│       ├── __main__.py                 # python -m konsole_manager
│       ├── app.py                      # QApplication 起動
│       ├── dbus/
│       │   ├── __init__.py
│       │   ├── konsole_service.py      # サービス検出・接続
│       │   ├── window_proxy.py         # /Windows/N ラッパ
│       │   └── session_proxy.py        # /Sessions/N ラッパ
│       ├── models/
│       │   ├── __init__.py
│       │   ├── session_info.py
│       │   └── window_info.py
│       ├── repositories/
│       │   ├── __init__.py
│       │   └── session_repository.py
│       ├── ui/
│       │   ├── __init__.py
│       │   ├── main_window.py
│       │   ├── sidebar_view.py
│       │   ├── bulk_send_panel.py
│       │   ├── new_session_dialog.py
│       │   └── status_indicator.py
│       ├── notify/
│       │   ├── __init__.py
│       │   └── notifier.py
│       └── utils/
│           ├── __init__.py
│           └── poller.py               # QTimer ベースのポーリング基盤
└── tests/
    ├── unit/
    │   ├── test_session_repository.py
    │   ├── test_data_models.py
    │   └── test_poller.py
    └── integration/
        └── test_dbus_probe.py          # 実機 Konsole 必須・スキップ可能
```

### D-Bus インターフェース要約（実装で参照）

- **サービス検出**: `org.freedesktop.DBus.list_names()` → `org.kde.konsole-<PID>` プレフィックス絞り込み
- **Window** (`/Windows/N`, `org.kde.konsole.Window`):
  - `sessionList() → as` / `sessionCount() → i`
  - `currentSession() → i` / `setCurrentSession(i)`
  - `newSession() → i` / `newSession(s) → i` / `newSession(s, s) → i`
- **Session** (`/Sessions/N`, `org.kde.konsole.Session`):
  - `sendText(s)` / `runCommand(s)` — read-only セッションで拒否
  - `foregroundProcessId() → i`（0 = アイドル）
  - `setMonitorActivity(b)` / `setMonitorSilence(b)`
  - `title(i) → s` / `setTitle(i, s)`（role: 0 = local, 1 = remote）
  - `getAllDisplayedText(b) → s`
  - `processId() → i` / `shellSessionId() → i`
- **シグナル**（実機検証必須・T02 で確認する）:
  - `org.kde.konsole.Session` の `finished()` / `bellRequest(s)` / 活動通知系

### 横断的方針

- **エラーハンドリング**: D-Bus 呼び出しは `QDBusReply.isValid()` で必ずチェック。失敗時は専用例外 `KonsoleDBusError` を発生させ、UI 層で `QStatusBar` に表示する
- **ポーリング間隔**: デフォルト 1500ms。設定で 500ms〜5000ms に調整可
- **マルチウィンドウ対応**: Konsole が複数起動している場合に備え、サービス検出は常に複数結果を扱う設計（MVP では先頭のみ使用、UI で切替可能な拡張余地を残す）
- **ライセンス**: GPL-3.0（PyQt6 が GPL のため必然）

### 性能目標

- 起動から UI 表示まで 1 秒以内（idle 状態）
- 常駐時メモリ ≤ 80 MB（claudinal 比 1/4 以下が目標）
- ポーリング 1500ms 時の CPU 使用率 ≤ 1%（idle セッション 5 個想定）

## レッドフラグ事前回避

- **巨大関数禁止**: D-Bus ラッパは1メソッド1責務。`KonsoleService` は検出と接続のみ、`WindowProxy` は Window I/F のみ
- **マジックナンバー禁止**: ポーリング間隔・タイトル role などは `constants.py` に集約
- **エラー握り潰し禁止**: `QDBusReply.isValid()` を常に確認、無視するなら `logger.debug` に理由を書く
- **同期 sleep 禁止**: ポーリングは `QTimer` のみ。`time.sleep` は test fixture 以外で使用しない

## 参考資料

- KDE Konsole D-Bus API: https://api.kde.org/konsole/html/classKonsole_1_1Session.html
- PyQt6 QtDBus: https://www.riverbankcomputing.com/static/Docs/PyQt6/api/qtdbus/qtdbus-module.html
- 旧実装（移行元）: `/home/kosame/github/claudinal`
- freedesktop.org Notification Spec: https://specifications.freedesktop.org/notification-spec/latest/
