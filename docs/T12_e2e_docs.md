# タスク: E2E 動作検証 & ドキュメント整備
ID: T12
Thread: konsole-manager-init
Agent: backend-specialist
状態: pending

## 概要

T01〜T11 を結合した状態で、実機 Konsole に対する E2E シナリオを手動で実行し、結果を `docs/e2e_report.md` に記録する。同時に、README・インストール手順・トラブルシューティング・既知の制限を整備する。最後にメモリ・CPU 使用量を計測し性能目標との差分を記録する。

## 実装詳細

### 1. ファイル

- 新規: `docs/e2e_report.md`
- 新規: `docs/troubleshooting.md`
- 修正: `README.md`（インストール・起動・トラブルシューティングへのリンク・既知の制限を追加）

### 2. E2E シナリオ（手動実行）

`docs/e2e_report.md` に以下のシナリオを記載し、各々の OK/NG と備考を記録する。

| ID | シナリオ | 期待結果 |
|----|---------|---------|
| E2E-1 | Konsole 1 ウィンドウ起動 → KonsoleManager 起動 | サイドバーに既存セッションが表示される |
| E2E-2 | Konsole で新タブを開く（Ctrl+Shift+T） | 1.5 秒以内にサイドバーに新タブが反映される |
| E2E-3 | Konsole で `sleep 5` 実行 | サイドバーの状態インジケータが緑（RUNNING）に変化、5 秒後に灰（IDLE）に戻る |
| E2E-4 | サイドバーの別タブをクリック | Konsole 側のアクティブタブが切り替わる |
| E2E-5 | 「Send to Selected」で `pwd` 送信 | 選択タブに pwd が入力・実行される |
| E2E-6 | 「Send to All」で `echo all` 送信 | 全タブに echo all が実行される |
| E2E-7 | read-only セッション（Ctrl+S 後）に送信 | "failed: [N]" バナーが表示される |
| E2E-8 | 別タブで `printf '\\a'`（ベル） | デスクトップ通知が表示される |
| E2E-9 | 通知をクリック | 該当タブに切り替わる |
| E2E-10 | 「+」ボタンで新規セッション作成（Profile=default, Dir=/tmp） | 新タブが /tmp で開く、サイドバーに反映 |
| E2E-11 | KonsoleManager を閉じる | プロセスが終了、Konsole は影響なし |
| E2E-12 | Konsole が後から起動 → KonsoleManager 再起動 | サイドバーが正しく表示される |
| E2E-13 | 2 つの Konsole ウィンドウを起動 | （既知の制限）先頭ウィンドウのみ表示されること、ステータスバーに警告メッセージ |

### 3. 性能計測

`docs/e2e_report.md` の末尾に以下の表を埋める:

| 項目 | 目標 | 実測 | 判定 |
|------|------|------|------|
| 起動時間（idle, ウィンドウ表示まで） | ≤ 1s | - | - |
| 常駐メモリ（idle, セッション 5 個） | ≤ 80 MB | - | - |
| CPU 使用率（idle, 1500ms ポーリング） | ≤ 1% | - | - |
| claudinal との差（メモリ） | 1/4 以下 | - | - |

計測方法:
- 起動時間: `time poetry run konsole-manager` を 3 回実行し中央値
- メモリ: `ps -o rss= -p $(pgrep -f konsole_manager)` × 5 サンプル平均
- CPU: `top -b -n 1 -p $(pgrep -f konsole_manager)` × 10 サンプル平均
- claudinal 比較: 同じ手順を claudinal にも適用

### 4. README.md 構成

```markdown
# KonsoleManager

軽量 KDE Konsole リモコン。サイドバー型の常駐アプリで、複数タブの状態確認・コマンド一括送信・通知を提供する。

## なぜ作ったか
（claudinal が Electron で重い、ゲームと共存できない、KDE ネイティブが欲しい）

## 必要環境
- Fedora 39 以降（KDE Plasma）
- Python 3.11+
- Konsole 22.0+

## インストール
（poetry install）

## 起動
（poetry run konsole-manager）

## 機能
- セッション一覧サイドバー
- 実行状態インジケータ
- アクティビティ通知
- 一括コマンド送信
- 新規セッション作成

## 既知の制限
- 出力のリアルタイムストリームは取得できない（ポーリングのみ）
- 複数 Konsole ウィンドウは MVP では先頭のみ対応
- read-only セッションへの送信は拒否される（仕様）
- D-Bus シグナルの動作は環境依存（dbus_probe_report.md 参照）

## トラブルシューティング
[docs/troubleshooting.md](docs/troubleshooting.md) を参照
```

### 5. troubleshooting.md

頻出問題への対処を記載:
- "Konsole not running" が出る → Konsole が D-Bus 公開しているか確認 (`qdbus | grep konsole`)
- 通知が出ない → `QSystemTrayIcon.isSystemTrayAvailable()` が False の可能性
- send が拒否される → セッションが read-only（Ctrl+S）になっていないか
- ポーリングが重い → `QSettings` の `poll_interval_ms` を 3000 等に変更

## 完了条件

- [ ] `e2e_report.md` の全シナリオが OK で記録されている（NG があれば該当タスクに差し戻し）
- [ ] 性能計測値が記録され、目標との差が判定されている
- [ ] README.md が整備されている
- [ ] troubleshooting.md が作成されている
- [ ] 必要なら `dbus_probe_report.md` の最終結果が反映されている

## 受け入れ条件（AC）

このタスクは品質保証・ドキュメント整備が目的のため、機能 AC ではなく完了確認を AC として扱う。

### AC-T12-1: E2E シナリオ全件 OK

- **Given**: T01〜T11 完了済み・実機 Konsole 環境
- **When**: e2e_report.md の 13 シナリオを順次実行
- **Then**: 全シナリオが OK 判定で記録される（NG があれば該当タスクの再修正をブロッカーとして起票）

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| 実行環境 | env | Fedora 39 + KDE Plasma 6 + Konsole 24 | - |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| OK 件数 | int | 13 | NG=0 |

### AC-T12-2: 性能目標達成

- **Given**: idle 状態のセッション 5 個
- **When**: 計測手順を実行
- **Then**: メモリ ≤ 80 MB、CPU ≤ 1%、起動 ≤ 1s

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| メモリ (RSS) | MB | ≤ 80 | 5 サンプル平均 |
| CPU 使用率 | % | ≤ 1 | 10 サンプル平均 |
| 起動時間 | s | ≤ 1 | 3 回中央値 |

### AC-T12-3: 異常系 — Konsole 未起動時の起動

- **Given**: Konsole が 1 つも起動していない
- **When**: KonsoleManager を起動
- **Then**: ウィンドウは表示され、ステータスバーに "Konsole not running" と表示される、クラッシュしない

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| Konsole 状態 | env | 未起動 | - |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| ウィンドウ表示 | bool | True | |
| ステータスバー | str | "Konsole not running" | |

### AC-T12-4: 境界値 — KonsoleManager 起動後に Konsole を起動

- **Given**: KonsoleManager 起動済み（"Konsole not running" 状態）
- **When**: 後から Konsole を起動
- **Then**: 次回ポーリング（最大 1.5s 後）にサイドバーに反映される

## テスト実装方針

> **適用除外**: 手動 E2E が中心のため自動テスト追加は最小限。ただし以下の追加を行う:

- `tests/integration/test_e2e_smoke.py` を追加し、`KONSOLE_PROBE_E2E=1` 環境変数があるときのみ動作するスモーク（KonsoleManager を 3 秒だけ動かして例外なく終了することを確認）
- 手動シナリオの結果は `e2e_report.md` で管理

## エラーハンドリング

- E2E で発見された不具合は該当タスク（T01〜T11）に差し戻し、`docs/e2e_report.md` の備考に該当 ID を記録
- 性能目標未達の場合、原因（ポーラ過負荷・モデル更新の重さ等）を analyzer / debugger に依頼

## 進捗ログ

<!-- agentが更新 -->
