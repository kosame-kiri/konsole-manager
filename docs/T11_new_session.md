# タスク: 新規セッション作成ダイアログ（プロファイル/ディレクトリ）
ID: T11
Thread: konsole-manager-init
Agent: frontend-specialist
状態: pending

## 概要

「+」ボタンで新規セッションを Konsole に作成するダイアログを実装する。プロファイル名と初期ディレクトリを入力できる。プロファイル一覧は `~/.local/share/konsole/*.profile` から取得（D-Bus に list profiles API がないため）。

## 実装詳細

### 1. ファイル

- 新規: `src/konsole_manager/ui/new_session_dialog.py`
- 新規: `src/konsole_manager/utils/profiles.py`
- 修正: `src/konsole_manager/ui/main_window.py`（ヘッダーに「+」ボタン追加）

### 2. `profiles.py`

```python
def list_profile_names() -> list[str]:
    """~/.local/share/konsole/*.profile から名前部分を抽出。
    存在しない/空の場合は空リストを返す。"""

PROFILES_DIR = Path.home() / ".local" / "share" / "konsole"
```

実装ポイント:
- `glob("*.profile")` で列挙
- `path.stem` を返す
- `~/.local/share/konsole` がなくてもエラーにしない

### 3. `NewSessionDialog`（`new_session_dialog.py`）

```python
class NewSessionDialog(QDialog):
    def __init__(self, profiles: list[str], parent: QWidget | None = None) -> None: ...

    @property
    def profile(self) -> str | None: ...
    @property
    def directory(self) -> str | None: ...
```

UI 構成:
- `QFormLayout`
  - "Profile": `QComboBox`（先頭に空文字 "(default)"、続いて profiles）
  - "Working Directory": 横並び `QLineEdit` + `QPushButton("Browse...")`（`QFileDialog.getExistingDirectory`）
- ボタンボックス: OK / Cancel

ロジック:
- OK 押下時、`profile` が "(default)" なら `None` を返す
- `directory` が空文字なら `None`
- `Path(directory).is_dir()` で検証、不正なら `QMessageBox.warning` を出して accept しない

### 4. `MainWindow` のヘッダー追加

- ヘッダー右側に `QPushButton("+")` を配置
- クリックで `_show_new_session_dialog`:
  ```python
  def _show_new_session_dialog(self) -> None:
      profiles = list_profile_names()
      dlg = NewSessionDialog(profiles, self)
      if dlg.exec() == QDialog.DialogCode.Accepted:
          try:
              new_id = self._repository.create_session(dlg.profile, dlg.directory)
              self._repository.refresh()
              self._repository.set_current(new_id)
          except KonsoleDBusError as e:
              self.statusBar().showMessage(f"failed to create session: {e}", 5000)
  ```

## 完了条件

- [ ] 「+」ボタンからダイアログが開く
- [ ] プロファイル選択肢が `~/.local/share/konsole/*.profile` から取得される
- [ ] OK で新規タブが Konsole に開く（実機検証）
- [ ] 不正なディレクトリでバリデーションエラー
- [ ] 作成後、サイドバーに新タブが追加されアクティブになる
- [ ] mypy / ruff pass

## 受け入れ条件（AC）

### AC-T11-1: 正常系 — プロファイルとディレクトリ指定で作成

- **Given**: `~/.local/share/konsole/Dev.profile` が存在、ダイアログに Profile=Dev, Directory=`/tmp` を入力
- **When**: OK クリック
- **Then**: `repository.create_session("Dev", "/tmp")` が呼ばれ、戻り値の session_id で `set_current` が呼ばれる

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| profile | str | "Dev" | プロファイル存在 |
| directory | str | "/tmp" | 存在するディレクトリ |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| create_session 引数 | tuple | ("Dev", "/tmp") | |
| set_current 呼び出し | call | (new_id,) | |

### AC-T11-2: 正常系 — デフォルト指定

- **Given**: Profile="(default)", Directory=空
- **When**: OK
- **Then**: `repository.create_session(None, None)` が呼ばれる

### AC-T11-3: 異常系 — 不正ディレクトリ

- **Given**: Directory=`/nonexistent/path`
- **When**: OK
- **Then**: `QMessageBox.warning` が表示され、ダイアログは閉じない、`create_session` は呼ばれない

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| directory | str | "/nonexistent/path" | is_dir=False |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| QMessageBox 表示 | bool | True | |
| create_session 呼び出し | - | なし | |

### AC-T11-4: 境界値 — プロファイルディレクトリ不在

- **Given**: `~/.local/share/konsole/` が存在しない
- **When**: `list_profile_names()` を呼ぶ
- **Then**: 例外なく空配列を返す

| 入力 | 型 | 値の例 | 制約 |
|------|---|--------|------|
| PROFILES_DIR | path | 不存在 | |

| 出力 | 型 | 値の例 | 条件 |
|------|---|--------|------|
| 戻り値 | list[str] | [] | 例外なし |

### AC-T11-5: 異常系 — 作成失敗（D-Bus エラー）

- **Given**: `repository.create_session` が `KonsoleDBusError` を投げる
- **When**: OK クリック
- **Then**: ステータスバーに "failed to create session: ..." が 5 秒表示される

## テスト実装方針

> **テストファースト必須**

- テスト種別: コンポーネント（pytest-qt）+ ユニット
- テストファイル:
  - `tests/unit/test_profiles.py`（AC-T11-4）
  - `tests/unit/test_new_session_dialog.py`（AC-T11-1〜3, 5）
- `monkeypatch` で `PROFILES_DIR` を一時ディレクトリに差し替え
- `QFileDialog` は実際には開かず、ダイアログ内のメソッドを直接呼ぶ単体テスト

## エラーハンドリング

- `KonsoleDBusError` はステータスバーで通知
- `Path.is_dir()` チェックで早期バリデーション
- ファイルシステムアクセス失敗時は警告ログ + 空リスト

## 進捗ログ

<!-- agentが更新 -->
