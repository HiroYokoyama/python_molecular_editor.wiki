# コマンドラインオプション

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Command-Line-Options)

このページでは、すべてのフラグ、位置引数、そして実行時の挙動を変える環境変数を解説します。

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

指定すると、MoleditPy はこのファイルを起動直後に開きます。`File ▸ Open`／`Import` の該当アクションを使ったのとまったく同じ扱いです。パーサ自体には拡張子の制限はありません — 実際に何が起きるかはファイルの中身次第で、対応していない/壊れたファイルは GUI の「開く」ダイアログから開いた場合とまったく同じ失敗の仕方をします。

```bash
moleditpy molecule.mol
moleditpy project.pmeprj
```

-----

## フラグ

### `-h`, `--help`

使用方法を表示して終了します。

### `--version`

`MoleditPy {VERSION}` を表示し、GUI を開かずに終了します。

```bash
moleditpy --version
# MoleditPy <version>
```

### `--safe`

すべてのプラグインを読み込まずに起動します。

- `~/.moleditpy/plugins/` 以下のファイルは検出も実行もされないため、プラグインのファイルオープナー、3D スタイル、メニュー項目は使えません。
- `Plugin ▸ Plugin Manager...` を開くと、一覧の代わりに「Plugins are disabled (safe mode).」と表示されます。
- 壊れたプラグインによるクラッシュからの復旧や、問題がプラグインに起因するかの切り分けに使います。

```bash
moleditpy --safe
```

### `--install-plugin PATH`

**GUI を開かずに**プラグインをインストールします。

1. `PATH` が存在しない場合は `Error: Plugin path not found: {path}` を表示して終了コード `1` で終了します。
2. 名前・作者・バージョン・説明・パス・SHA-256 を表示し、確認を求めます。
   ```
   Do you want to proceed with installation? (y/N):
   ```
   `y` のときだけ続行します。それ以外は `Installation aborted.` と表示して終了コード `0` で終了します。`.zip` は名前やバージョンを事前に表示できません。
3. `y` の場合、ファイル/zip/フォルダを `~/.moleditpy/plugins/` にコピーします（[Using Plugins](./Using-Plugins-JP) を参照）。成功時は `Success: {msg}`（終了コード `0`）、失敗時は `Error: {msg}`（終了コード `1`）を表示します。

この確認の入力を待つため、対話的なターミナル利用を想定しています（初回セットアップのスクリプト化など）— 完全に無人実行するための `--yes`/`--force` のようなフラグで確認をスキップする手段はありません。

```bash
moleditpy --install-plugin ~/Downloads/my_plugin.py
moleditpy --install-plugin ~/Downloads/some_plugin.zip
moleditpy --install-plugin ~/Downloads/some_plugin_folder/
```

### `-r`, `--run-plugin 名前 [引数]`

インストール済みのプラグインを単独で実行します。**`QApplication` もメインウィンドウも作らず**、プラグインの `initialize()` も呼びません。フォルダ型プラグインは `python -m 名前 引数`、単一ファイルのプラグインは `python 名前.py 引数` と同じように動きます。

- 実行できるのは **`__main__.py` を持つ、有効なフォルダ型プラグイン**、または（5.3.2 以降）**トップレベルに `if __name__ == "__main__":` ブロックを持つ、有効な単一ファイルのプラグイン** だけです。`名前` はフォルダ名、または `.py` を除いたファイル名で、カテゴリーフォルダの中にあるものも見つかります。
- `名前` 以降の引数は、オプションも含めてそのままプラグインに渡されます。`moleditpy -r job_server serve --config x.json` なら、`serve --config x.json` は MoleditPy ではなくプラグインが受け取ります。
- プラグインの `sys.exit(code)` が MoleditPy の終了コードになります。名前が見つからない、同じ名前のプラグインが2つある、`名前` がない、の場合はエラーを表示して `2` で終了します。
- `--safe` はプラグインを読み込まないため、`--safe --run-plugin` はエラー（終了コード `2`）です。
- 作業ディレクトリは変わらないため、相対パスのファイル引数はコマンドを実行した場所から解決されます。
- 起動バナーは表示しません。プラグインの出力をそのまま別のプログラムに渡せます（`moleditpy -r job_server status | jq`）。

```bash
moleditpy -r job_server gui          # Job Server のウィンドウ
moleditpy -r job_server serve        # Job Server のデーモン
moleditpy -r job_manager -m          # Job Manager の Host Monitor
```

### `--list-plugins`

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

Qt のオプション（`-platform offscreen`、`-style`、`-geometry` など）のように MoleditPy が解釈しない引数は、そのまま Qt に渡されます。MoleditPy のフラグと組み合わせて使えます：

```bash
moleditpy --safe -platform offscreen
```

-----

## 環境変数

起動前にシェルで設定してください。

### `MOLEDITPY_HEADLESS`

空でない値を設定すると、MoleditPy は操作を止めるダイアログを出しません。エラーのポップアップとファイル読み込みの警告は表示されず、読み込みエラーはステータスバーだけに出ます。自動実行やヘッドレス実行で、クリック待ちになるのを防ぐためのものです。起動フラグではなく、起動後の動作を変えます。

### `QT_QPA_PLATFORM`

MoleditPy 自身のコードでは読み取られていません — これは **Qt/PySide6 の環境変数** であり、`moleditpy` の Python コードが動く前に Qt のプラットフォーム抽象化レイヤー自体が読み取ります。`offscreen` に設定すると、実際のディスプレイ/X サーバ/コンポジタなしで Qt を描画できるようになります。これにより、ヘッドレスな CI ランナーや `DISPLAY` のない SSH セッションでも MoleditPy を起動できます。実ディスプレイもこの変数もない状態では、Qt はプラットフォームプラグインエラーで初期化に失敗します（[Troubleshooting Common Issues](./Troubleshooting-Common-Issues-JP) 参照）。

```bash
MOLEDITPY_HEADLESS=1 QT_QPA_PLATFORM=offscreen moleditpy --safe
```

-----

## 「次回」起動に影響する設定（CLI フラグではないが、起動時に読み取られるもの）

`~/.moleditpy/settings.json` の次の 2 つのキーは、ウィンドウを開く前に読み込まれます。通常は `Settings ▸ Settings... ▸ Other` で設定します。

| キー | 起動時の効果 |
| :--- | :--- |
| `log_to_file`（bool、既定 `False`） | `true` の場合、ログが `~/.moleditpy/moleditpy.log` にも書き込まれます（1 ファイルあたり 1 MiB、バックアップ 3 世代）。 |
| `log_level_debug`（bool、既定 `False`） | `true` の場合、ログレベルが `INFO` ではなく `DEBUG` になります。 |

ファイルがない、または JSON が不正な場合は、どちらも `False` になります。

-----

## 関連ページ

- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues-JP) — `QT_QPA_PLATFORM`/OpenGL/プラグイン読み込みの問題への対処
- [Using Plugins](./Using-Plugins-JP) — `--install-plugin` を超えたインストール/アンインストール/セーフモードの全体像
