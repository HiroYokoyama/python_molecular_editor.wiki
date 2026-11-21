# コマンドラインオプション

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Command-Line-Options)

MoleditPy の CLI は `main.py` 内で `argparse`（`prog="moleditpy"`）により定義されています。このページでは、すべてのフラグ、位置引数、そして実行時の挙動を変える環境変数を解説します。

```
usage: moleditpy [-h] [--version] [--safe] [--install-plugin PATH]
                 [-r NAME [ARGS] ...] [--list-plugins] [file]
```

-----


## 目次

- [位置引数](#位置引数)
- [フラグ](#フラグ)
- [未知の引数（Qt へのパススルー）](#未知の引数qt-へのパススルー)
- [環境変数](#環境変数)
- [「次回」起動に影響する設定（CLI フラグではないが、起動時に読み取られるもの）](#次回起動に影響する設定cli-フラグではないが起動時に読み取られるもの)
- [関連ページ](#関連ページ)

## 位置引数

### `file`（省略可）

> `nargs="?", default=None` — 「起動時に開くファイル」

指定すると、MoleditPy はこのファイルを起動直後に開きます。`File ▸ Open`／`Import` の該当アクションを使ったのとまったく同じ扱いです。パーサ自体には拡張子の制限はありません — 実際に何が起きるかはファイルの中身次第で、対応していない/壊れたファイルは GUI の「開く」ダイアログから開いた場合とまったく同じ失敗の仕方をします。

```bash
moleditpy molecule.mol
moleditpy project.pmeprj
```

-----

## フラグ

### `-h`, `--help`

標準の argparse ヘルプテキストです。使用方法を表示して終了します。

### `--version`

`action="version"` — 全 OS で `MoleditPy {VERSION}` を表示し、GUI を作成する前に終了します。`VERSION` は `moleditpy/src/moleditpy/utils/constants.py` から取得します。

```bash
moleditpy --version
# MoleditPy <version>
```

### `--safe`

> `action="store_true", default=False` — 「セーフモードで起動：すべてのプラグインの読み込みをスキップ」

`MainWindow(initial_file=..., safe_mode=True)` にそのまま渡されます。`ui/main_window_init.py` では、セーフモード時は `self.host.plugin_manager = None` として `PluginManager` 自体をまったく構築せず、`"Safe mode: plugins disabled."` とログに記録します。結果として：

- `~/.moleditpy/plugins/` 以下のプラグイン `.py` ファイルは一切検出・読み込み・`initialize()` されません — ファイルオープナーや 3D スタイル、メニューアクションを提供するプラグインも含みます。
- `Plugin ▸ Plugin Manager...` を開くと、プラグイン一覧の代わりに「Plugins are disabled (safe mode).」という情報ダイアログが表示されます（`PluginManager` インスタンスが存在せず一覧できないため）。
- 壊れた/非互換なプラグインが原因のクラッシュから復旧したい場合や、問題の切り分けでプラグインの有無を確認したい場合に使用します。

```bash
moleditpy --safe
```

### `--install-plugin PATH`

> `metavar="PATH"` — 「.py ファイル、.zip、またはフォルダからプラグインをインストール（ヘッドレス）」

GUI を **まったく起動せずに** プラグインをインストールします — `QApplication` が作られる前に実行・終了する独立したコードパスです。

1. `PATH` を絶対パスに解決します。存在しない場合は `Error: Plugin path not found: {path}` を表示して終了コード `1` で終了します。
2. プラグインの SHA-256 を計算します（`PluginManager.compute_sha256`）— `.py` ファイルや `.zip` の場合はファイル自体のハッシュ、フォルダの場合は内容から導出されたハッシュです。
3. パスが `__init__.py` を含むフォルダの場合、その `__init__.py` からメタデータ（`PLUGIN_NAME`、`PLUGIN_AUTHOR`、`PLUGIN_VERSION`、`PLUGIN_DESCRIPTION` の各定数、`get_plugin_info_safe` 参照）を読み取ります。単体の `.py` ファイルも同様です。`.zip` の場合はインストール前のメタデータプレビューはありません。
4. 確認用のサマリー（名前・作者・バージョン・説明・パス・SHA-256）を表示し、対話的に確認を求めます：
   ```
   Do you want to proceed with installation? (y/N):
   ```
   `y` の入力のみが処理を続行させます。それ以外（Enter のみを含む）は `Installation aborted.` と表示して終了コード `0` で終了します。
5. `y` の場合、`PluginManager.install_plugin(path)` を呼び出し、そのファイル/zip/フォルダを `~/.moleditpy/plugins/` にコピーします（「インストール」の詳細は [Using Plugins](./Using-Plugins-JP) を参照）。成功時は `Success: {msg}` を表示して終了コード `0`、失敗時は `Error: {msg}` を表示して終了コード `1` です。

このパスは `input()` を呼び出すため、対話的なターミナル利用を想定しています（初回セットアップのスクリプト化など）— 完全に無人実行するための `--yes`/`--force` のようなフラグで確認をスキップする手段はありません。

```bash
moleditpy --install-plugin ~/Downloads/my_plugin.py
moleditpy --install-plugin ~/Downloads/some_plugin.zip
moleditpy --install-plugin ~/Downloads/some_plugin_folder/
```

### `-r`, `--run-plugin 名前 [引数]`

> `nargs=argparse.REMAINDER, metavar="NAME [ARGS]"` — "Run a plugin's command line without opening the editor"

インストール済みのプラグインを単独で実行します。**`QApplication` もメインウィンドウも作らず**、プラグインの `initialize()` も呼びません。フォルダ型プラグインでは、プラグインの親フォルダを `sys.path` に加えて `python -m 名前 引数` を実行したのと同じ動作です（`runpy.run_module(名前, run_name="__main__")`）。単一ファイルのプラグインでは `python 名前.py 引数` と同じ動作で（`runpy.run_path`）、`sys.argv[0]` はファイルのパス、そのフォルダが `sys.path` に加わります。

- 実行できるのは **`__main__.py` を持つ、有効なフォルダ型プラグイン**、または（5.3.2 以降）**トップレベルに `if __name__ == "__main__":` ブロックを持つ、有効な単一ファイルのプラグイン** だけです。`名前` はフォルダ名、または `.py` を除いたファイル名で、カテゴリーフォルダの中にあるものも見つかります。このブロックはファイルを実行せず、構文解析して見つけます。
- `名前` 以降の引数は、オプションも含めてそのままプラグインに渡されます。`moleditpy -r job_server serve --config x.json` なら、`serve --config x.json` は MoleditPy ではなくプラグインが受け取ります。
- プラグインの `sys.exit(code)` が MoleditPy の終了コードになります。名前が見つからない、同じ名前のプラグインが2つある、`名前` がない、の場合はエラーを表示して `2` で終了します。
- `--safe` はプラグインを読み込まないため、`--safe --run-plugin` はエラー（終了コード `2`）です。
- 作業ディレクトリは変わりません。`sys.path` にプラグインの親フォルダを加えるだけなので、相対パスのファイル引数はコマンドを実行した場所から解決されます。
- 起動バナーは表示しません。プラグインの出力をそのまま別のプログラムに渡せます（`moleditpy -r job_server status | jq`）。

```bash
moleditpy -r job_server gui          # Job Server のウィンドウ
moleditpy -r job_server serve        # Job Server のデーモン
moleditpy -r job_manager -m          # Job Manager の Host Monitor
```

### `--list-plugins`

> `action="store_true"` — "List the installed plugins, marking those --run-plugin can run, then exit"

起動バナーに続けて、プラグインフォルダと、インストール済みのすべてのプラグイン（フォルダ型・単一ファイル、有効・無効を問わず）を、名前・`PLUGIN_NAME`・`PLUGIN_VERSION`・場所とともに表示します。メタデータはプラグインを import せずに読むため、`--safe` と一緒でも使えます。`--run-plugin` で起動できるものには `[run]`、無効化されているものには `[disabled]` が付きます：

```
Plugin folder: /home/me/.moleditpy/plugins
(run: can be started with --run-plugin NAME)

  hello                        [disabled]       Hello 0.1  (hello.py)
  job_server                   [run]            Job Server 1.4.0  (Utility/job_server)
```

どちらのフラグも MoleditPy 5.3 以降が必要です。

-----

## 未知の引数（Qt へのパススルー）

パーサは `parse_args()` ではなく `parser.parse_known_args()` を呼び出しています。これは **Qt 自身のコマンドライン引数**（例：`-platform offscreen`、`-style`、`-geometry`）をそのまま `QApplication` に渡すためです — argparse が認識しない引数はすべて `remaining` として転送され、`QApplication` 生成時に `QApplication([sys.argv[0]] + remaining)` として追加されます。つまり MoleditPy 独自のフラグと Qt のフラグを組み合わせて使えます：

```bash
moleditpy --safe -platform offscreen
```

-----

## 環境変数

これらは argparse ではなく `os.environ` から直接読み取られます — 起動前にシェルで設定してください。

### `MOLEDITPY_HEADLESS`

2箇所でチェックされています：

- `main.py: setup_logging()` — **設定されている**場合（真とみなされる文字列であれば何でも）、GUI のエラーダイアログハンドラ（`_ErrorDialogHandler`。ERROR/CRITICAL のログレコードごとに `QMessageBox` をポップアップします）は**インストールされません**。自動化/ヘッドレス実行がクリックされることのないモーダルダイアログで止まってしまうのを防ぐためです。
- `ui/io_logic.py: _report_load_error()` — **設定されている**場合、読み込みエラーダイアログ（`QMessageBox.warning`）は表示されず、ステータスバーへのメッセージのみになります。設定しないと、ヘッドレス環境でファイル読み込みに失敗した際にモーダルの警告ボックスが表示されてしまいます。

これはメイン app の CLAUDE.md にある通り、MoleditPy 自体のテストスイートの実行方法でもあります：`MOLEDITPY_HEADLESS=1 QT_QPA_PLATFORM=offscreen python tests/run_all_tests.py ...`。`main.py` の CLI パースでは一切読み取られません — 起動フラグではなく、*起動後の挙動* を変えるものです。

### `QT_QPA_PLATFORM`

MoleditPy 自身のコードでは読み取られていません — これは **Qt/PySide6 の環境変数** であり、`moleditpy` の Python コードが動く前に Qt のプラットフォーム抽象化レイヤー自体が読み取ります。`offscreen` に設定すると、実際のディスプレイ/X サーバ/コンポジタなしで Qt を描画できるようになります。これにより、ヘッドレスな CI ランナーや `DISPLAY` のない SSH セッションでも MoleditPy を起動できます。実ディスプレイもこの変数もない状態では、Qt はプラットフォームプラグインエラーで初期化に失敗します（[Troubleshooting Common Issues](./Troubleshooting-Common-Issues-JP) 参照）。

```bash
MOLEDITPY_HEADLESS=1 QT_QPA_PLATFORM=offscreen moleditpy --safe
```

-----

## 「次回」起動に影響する設定（CLI フラグではないが、起動時に読み取られるもの）

`main.py` は Qt/ロギングの構成前に `~/.moleditpy/settings.json` を読み取ります（`_read_startup_log_settings()`）。具体的には、通常は `Settings ▸ Settings... ▸ Other` から設定する 2 つのキーです：

| キー | 起動時の効果 |
| :--- | :--- |
| `log_to_file`（bool、既定 `False`） | `true` の場合、`RotatingFileHandler` が接続され `~/.moleditpy/moleditpy.log` に書き込まれます（1 ファイルあたり 1 MiB、バックアップ 3 世代）。 |
| `log_level_debug`（bool、既定 `False`） | `true` の場合、ルートロガーのレベルが `INFO` ではなく `DEBUG` になります。 |

これらは CLI フラグではありません — `--log-to-file` のようには設定できません — が、ウィンドウが開く前にディスクから読み取られるという点で起動時設定のように振る舞います。解析に失敗した場合（ファイルなし、JSON 不正など）は静かに `(False, False)` にフォールバックします。

-----

## 関連ページ

- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues-JP) — `QT_QPA_PLATFORM`/OpenGL/プラグイン読み込みの問題への対処
- [Using Plugins](./Using-Plugins-JP) — `--install-plugin` を超えたインストール/アンインストール/セーフモードの全体像
