# タスク: D-Bus 接続確認スクリプト & 実機検証
ID: T02
Thread: konsole-manager-init
Agent: backend-specialist
状態: pending

## 概要

実装に入る前に、Konsole の D-Bus インターフェースが本当に手元の Fedora KDE 環境で動くかを検証する。仕様書記載の D-Bus メソッドのうち、特に「シグナルの実際の発火状況」と「`getAllDisplayedText` の挙動」を確認し、その結果を `docs/dbus_probe_report.md` に記録する。後続タスクの設計判断（シグナル使う vs ポーリング）はこの結果に依存する。

## 実装詳細

### 1. プローブスクリプト

ファイル: `scripts/dbus_probe.py`

役割: 実機 Konsole に対して D-Bus 呼び出しを順次実行し、結果を JSON でダンプする。プロダクションコードからは独立（`src/` 配下ではなく `scripts/` 配下に置く）。

実行手順を README に追記:
```bash
poetry run python scripts/dbus_probe.py --json > /tmp/probe.json
```

### 2. 確認項目（必須）

スクリプトは以下を順に実行し、各項目に成功/失敗/値を記録する:

1. **サービス検出**: `ListNames` から `org.kde.konsole-` プレフィックスを抽出。0 件なら `ERROR: no konsole running`
2. **Window 列挙**: 検出した各サービスに対し `/Windows/1` を introspect
3. **`sessionList()`**: 結果（QStringList）を取得しログ
4. **`sessionCount()` / `currentSession()`**: int 取得
5. **各 Session に対し**:
   - `title(0)` / `title(1)`
   - `processId()` / `foregroundProcessId()`
   - `getAllDisplayedText(false)` の先頭 200 文字
6. **シグナル受信テスト**:
   - 各 Session の `org.kde.konsole.Session` インターフェースの `finished` / `bellRequest` / その他活動系シグナルに `connect`
   - 30 秒間ループしてシグナルが届いた回数をカウント
   - ユーザー操作手順を README に明記:
     - 「Konsole で `sleep 3 && echo done` を実行 → finished シグナル来るか確認」
     - 「Konsole で `printf '\\a'` を実行 → bellRequest シグナル来るか確認」

### 3. 書き込み呼び出し（read-only 拒否確認）

- `sendText("# probe\n")` を実行し、`QDBusReply.isValid()` を確認
- 失敗時のエラーメッセージを記録

### 4. 結果レポート

ファイル: `docs/dbus_probe_report.md`

テンプレート:
```markdown
# D-Bus Probe Report

実行日: YYYY-MM-DD
環境: Fedora <ver> / KDE Plasma <ver> / Konsole <ver>

## 結果サマリ

| 項目 | 結果 | 備考 |
|------|------|------|
| サービス検出 | OK / NG | 検出数 N |
| sessionList | OK / NG | |
| getAllDisplayedText | OK / NG | |
| sendText (writable) | OK / NG | |
| finished シグナル | 受信 / 未受信 | |
| bellRequest シグナル | 受信 / 未受信 | |
| 活動系シグナル | 受信 / 未受信 | シグナル名: ... |

## 設計判断への影響

- finished シグナルが**届く** → T08 では「シグナル接続 + ポーリングはフォールバック」を採用
- finished シグナルが**届かない** → T08 ではポーリング 1 本

## 生ログ

（probe.json の中身）
```

### 5. 実機検証（手動実施）

backend-specialist は実機環境を持っていない可能性があるため、スクリプトを実装したらユーザーに実行を依頼する。レポートはユーザーが流した結果を貼り付けてもらう想定。

## 完了条件

- [ ] `scripts/dbus_probe.py` が実装されている（lint pass）
- [ ] スクリプトが Konsole 未起動時に意味のあるエラーを出して終了する
- [ ] `docs/dbus_probe_report.md` のテンプレートが配置されている
- [ ] README に実行手順が追記されている
- [ ] ユーザーが実行した結果が `dbus_probe_report.md` に記録されている（最終的に T08 着手前までに必須）

## 受け入れ条件（AC）

### AC-T02-1: 正常系 — Konsole 1 ウィンドウ起動状態でプローブ成功

- **Given**: Konsole が 1 ウィンドウ・2 セッション開いた状態
- **When**: `poetry run python scripts/dbus_probe.py --json` を実行
- **Then**: 終了コード 0 で JSON が stdout に出力され、`services` 配列の長さが 1、`windows[0].sessions` の長さが 2

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| Konsole 起動状態 | env | 2 セッション | tab を 2 つ開いた状態 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| stdout | json | `{"services":[{...}],"windows":[{"sessions":[...]}]}` | 妥当な JSON |
| 終了コード | int | 0 | |

### AC-T02-2: 異常系 — Konsole 未起動

- **Given**: Konsole プロセスが 1 つも起動していない
- **When**: `poetry run python scripts/dbus_probe.py` を実行
- **Then**: 終了コードが 2、stderr に `no konsole service found` と表示される

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| Konsole 起動状態 | env | 未起動 | `pgrep konsole` が空 |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| stderr | string | `ERROR: no konsole service found` | 終了直前に出力 |
| 終了コード | int | 2 | |

### AC-T02-3: 境界値 — 複数 Konsole 同時起動

- **Given**: Konsole が 2 ウィンドウ独立して起動している（各々別 PID）
- **When**: プローブを実行
- **Then**: `services` 配列の長さが 2 となり、それぞれの PID と sessionList が個別に記録される

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| Konsole 起動状態 | env | 2 ウィンドウ | PID が異なる 2 プロセス |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| services | array | 長さ 2 | 各要素に異なる service_name |

## テスト実装方針

> **適用除外**: 実機 D-Bus を必須とするため、ユニットテストの対象外。代わりに `tests/integration/test_dbus_probe.py` にスキップ可能な統合テストを 1 つ用意（環境変数 `KONSOLE_PROBE_E2E=1` が無ければ skip）。

- AC-T02-1 / AC-T02-3 は手動実行で確認、結果を `dbus_probe_report.md` に貼る
- AC-T02-2 は統合テストでも実装可能（Konsole が起動していない CI 環境を想定）

## エラーハンドリング

- D-Bus エラーは `dbus.exceptions.DBusException` をキャッチして stderr に整形表示
- `--verbose` フラグで詳細トレース、デフォルトは要約のみ
- スクリプトは 30 秒以上ハングしないよう、シグナル受信ループに `QTimer.singleShot(30000, app.quit)` を仕込む

## 進捗ログ

<!-- agentが更新 -->
