# プラグインの使い方

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Using-Plugins)

MoleditPy 5 の GUI プラグインは PySide6 を使用してください。PyQt6/PyQt5/PySide2 のプラグインは本体に読み込めません。本体は LGPL-3.0-or-later ですが、独立に開発されたプラグインは作者がライセンスを選べます。各プラグインには独自のライセンス条件が適用され、過去の公開版の条件は維持されます。詳細は [本体のライセンス方針](https://github.com/HiroYokoyama/python_molecular_editor/blob/main/LICENSING.md) を参照してください。

このページは、MoleditPy プラグインを **インストールして使う** ユーザー向けのページです。プラグインを *開発* したい場合は、メイン app リポジトリの `docs/PLUGIN_DEVELOPMENT_MANUAL_V5.md` を参照してください — このページではプラグイン開発 API はあえて重複させていません。

-----


## 目次

- [1. プラグインとは何か](#1-プラグインとは何か)
- [2. プラグインの置き場所](#2-プラグインの置き場所)
- [3. プラグインマネージャー（Plugin ▸ Plugin Manager...）](#3-プラグインマネージャーplugin--plugin-manager)
- [4. もう一つのインストール方法：--install-plugin](#4-もう一つのインストール方法--install-plugin)
- [5. セーフモード — 壊れたプラグインからの復旧](#5-セーフモード--壊れたプラグインからの復旧)
- [6. プラグインの無効化と削除](#6-プラグインの無効化と削除)
- [7. 公式プラグインコレクション](#7-公式プラグインコレクション)
- [8. 信頼についての注意](#8-信頼についての注意)
- [9. 関連ページ](#9-関連ページ)

## 1. プラグインとは何か

MoleditPy のプラグインは、あなたの個人用プラグインフォルダに置かれる 1 つの Python ファイル（または小さなフォルダ/zip パッケージ）です。読み込まれると MoleditPy はそれを実行し、プラグインがどのエントリポイントを定義しているかに応じて、メニュー項目、エクスポート/解析アクション、新しい拡張子のファイルオープナー、3D 描画スタイル、ツールバーボタンを追加したり、起動時に自動実行されたりします。プラグインは実行中のアプリケーション（現在の分子、2D シーン、3D ビューア）に完全にアクセスできます — サンドボックス化はされていないため、信頼できる提供元のプラグインのみをインストールしてください（プラグインが問題を起こした場合の復旧方法は下記の [セーフモード](#5-セーフモード--壊れたプラグインからの復旧) を参照）。

-----

## 2. プラグインの置き場所

プラグインフォルダは以下の場所です：

- **Windows：** `C:\Users\<あなた>\.moleditpy\plugins\`
- **macOS/Linux：** `~/.moleditpy/plugins/`

（`plugins/plugin_manager.py`：`self.plugin_dir = os.path.join(os.path.expanduser("~"), ".moleditpy", "plugins")`。）このフォルダは必要になった時点で自動的に作成されます。各プラグインは以下のいずれかです：

- `plugins/` 直下に置かれた単一の `.py` ファイル、または
- `__init__.py` を含むサブフォルダ（「パッケージ」プラグイン — 大型の公式プラグインのいくつか、例えば ORCA Result Analyzer はこの形式です）、または
- インストール時にサブフォルダへ展開される `.zip`。

-----

## 3. プラグインマネージャー（`Plugin ▸ Plugin Manager...`）

すべてのプラグイン操作はメインウィンドウの **Plugin** メニューから始まります。`Plugin ▸ Plugin Manager...` を開くと、検出されたすべてのプラグインが表形式で一覧表示されます：**Enabled**、**Status**、**Name**、**Version**、**Author**、**Location**（プラグインフォルダからの相対パス）、**Description**。

- **検索ボックス** — プラグイン名、作者、場所/パス、ステータス、または説明文からリアルタイムに絞り込み検索が行えます。
- **Enabled（有効化）列のチェックボックス** — 各行の **Enabled** 列に独立したチェックボックスがあります（デフォルトで有効）。チェックを外すとそのプラグインが無効化され、インポートやコード実行を行わずにマネージャー上には表示されたままとなります。設定は `~/.moleditpy/disabled_plugins.json` に保存され、ダイアログを閉じた際および次回起動時に自動反映されます。
- **変更は閉じたときに反映**（5.3.3 以降） — このダイアログで行ったインストール・削除・有効/無効の変更は、Plugin Installer と同様に、ダイアログを閉じたときにまとめて反映されます。再読み込みは1回だけで、実際に何か変更があった場合に限られます。変更せずに閉じても、すべてのプラグインの `initialize()` が再実行されることはありません。削除したプラグインは、ダイアログを閉じるまで読み込まれたままです。
- **Status** は色分けされています：緑色の **Loaded**（正常動作）、灰色の **Disabled**（チェック解除により無効化中）、灰色の **No Entry Point**（ファイルに `initialize()`/`run()`/`autorun()` のいずれも定義されておらず、何も起きなかった）、灰色の **Pending**（このダイアログでインストールされ、閉じたときに読み込まれる。5.3.3 以降）、赤色の **Error (Init): ...** / **Error (Autorun): ...**（起動時にプラグインが例外を投げた。メッセージはその表のセルにそのまま表示され、同じ例外はログにも記録されます — 詳細を探す場所は [Troubleshooting](./Troubleshooting-Common-Issues-JP) を参照）。
- **Reload Plugins** — プラグインフォルダを再スキャンし、すべてを最初から即座に再実行します。MoleditPy の再起動もダイアログを閉じる必要もありません。プラグインファイルを手動で編集/追加した後に使用します。
- **Open Plugin Folder** — OS のファイルブラウザで `~/.moleditpy/plugins/` を開きます。
- **Remove Plugin** — 行を選択してクリックすると、確認プロンプトの後にそのプラグインのファイル（パッケージプラグインの場合はフォルダ全体）を削除します。これは元に戻せません。
- **Explore Plugins Online** — ブラウザで公式の [Plugin Explorer](https://hiroyokoyama.github.io/moleditpy-plugins/explorer/) を開きます。ここで全カタログを閲覧し、`.py`/`.zip` をダウンロードして手動でインストールできます。
- 行をダブルクリックすると、そのプラグインの完全なメタデータ（名前/バージョン/作者/ステータス/場所/説明）がメッセージボックスで表示されます。

### ドラッグ&ドロップでのインストール

プラグインマネージャーのウィンドウ自体がドラッグ&ドロップに対応しています：`.py` ファイル、`.zip` アーカイブ、フォルダ（またはその `__init__.py`）をウィンドウにドロップし、表示される名前/作者/バージョン/説明/SHA-256 を確認すれば、プラグインフォルダにコピーされます。表には直ちに **Pending** として表示され（読み込み済みのプラグインを上書きした場合も同様）、ダイアログを閉じたとき（または **Reload Plugins** で）読み込まれます。

-----

## 4. もう一つのインストール方法：`--install-plugin`

GUI をまったく開かずに、コマンドラインからプラグインをインストールすることもできます：

```bash
moleditpy --install-plugin path/to/plugin.py
moleditpy --install-plugin path/to/plugin.zip
moleditpy --install-plugin path/to/plugin_folder/
```

同じ名前/作者/バージョン/説明/SHA-256 のサマリーを表示し、ファイルを `~/.moleditpy/plugins/` にコピーする前にターミナルで `y` の確認を求めます。フラグの完全なリファレンスは [Command-Line Options](./Command-Line-Options-JP) を参照してください。

### コマンドラインからプラグインを実行する（MoleditPy 5.3 以降）

一部のプラグインは、エディタを開かずに単独で実行することもできます。たとえば Job Server のデーモンや Job Manager のモニターです：

```bash
moleditpy --list-plugins             # インストール済みの全プラグイン。[run] が実行可能なもの
moleditpy -r job_server serve        # 実行する。名前以降の引数はプラグインに渡される
```

`__main__.py` を持つフォルダ型プラグインと、（5.3.2 以降）トップレベルに `if __name__ == "__main__":` ブロックを持つ単一ファイルのプラグインがこれに対応しています。詳しくは [Command-Line Options](./Command-Line-Options-JP#-r---run-plugin-名前-引数) を参照してください。

-----

## 5. セーフモード — 壊れたプラグインからの復旧

プラグインが起動時に MoleditPy をクラッシュさせる場合や、デバッグのためにプラグインの有無を切り分けたい場合は、以下で起動します：

```bash
moleditpy --safe
```

これによりプラグイン検出そのものがスキップされます — `plugin_manager` は `None` のままになり、プラグインファイルは1つも読み取られません。このモードで `Plugin ▸ Plugin Manager...` を開いても、プラグイン一覧の代わりに「Plugins are disabled (safe mode)」という情報メッセージが表示されるだけです。問題のあるプラグインを特定して削除/修正したら、通常どおり起動し直してください。

-----

## 6. プラグインの無効化と削除

一時的に使わない場合は **Plugin > Plugin Manager...** の **Enabled** のチェックを外します。ファイルを削除せずに無効化でき、設定は `~/.moleditpy/disabled_plugins.json` に保存されます。ダイアログを閉じると反映され、その時点でプラグインが読み込み解除されます。再度チェックすると有効に戻せます。

完全に削除する場合は対象の行を選び **Remove Plugin** を使います。確認後にファイル/フォルダを削除します。診断だけなら、先に無効化を使うと元に戻しやすくなります。

セーフモードではマネージャーを開けません。通常起動できない場合は、終了後に疑わしいプラグインをプラグインフォルダの外へ一時的に移動し、通常起動で確認してください。

-----

## 7. 公式プラグインコレクション

MoleditPy の公式プラグインは、別リポジトリ [`moleditpy-plugins`](https://github.com/HiroYokoyama/moleditpy-plugins) にあります。その `REGISTRY/plugins.json` ファイルが、Plugin Explorer と Plugin Installer プラグインの両方が参照する権威あるインデックスです。各レジストリエントリには、プラグインの id、表示名、現行バージョン、作者、一行説明、タグ、Python パッケージの依存関係、`downloadUrl`（`moleditpy-plugins` リポジトリ内の生ファイル、または大型プラグインの場合はプラグイン独自のスタンドアロンリポジトリのリリースアセット）、`supported_python_version`、`supported_os` が記録されています。

このコレクションからプラグインを入手する方法は 2 通りあります：

1. **Plugin Explorer（ブラウザ）** — <https://hiroyokoyama.github.io/moleditpy-plugins/explorer/>。プラグインマネージャーの **Explore Plugins Online** ボタンから直接アクセスできます。タグ/説明で閲覧し、`.py`/`.zip` をダウンロードして、プラグインマネージャーのウィンドウにドラッグするか `--install-plugin` を使ってください。
2. **Plugin Installer プラグイン** — これ自体が公式プラグインの1つです（[moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) 参照）。インストールすると、`Plugin ▸ Plugin Installer...` から、アプリを離れることなく **MoleditPy の中から** 更新確認とプラグインのインストール/更新ができます。同じ `plugins.json` レジストリを取得し、インストール済みバージョンと比較し、インストール前に各ダウンロードの SHA-256 をレジストリと照合し、レビュー済みバージョンから変更されていないことを確認します（不一致の場合はインストールを強制的にブロックします）。取得は常に `http`/`https` 経由のみです。

公式プラグインの全リスト（それぞれが何をするか、メニューのどこに現れるか、必要条件）については [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) を参照してください。

-----

## 8. 信頼についての注意

プラグインは MoleditPy 自体と同じ権限で動作し、サンドボックス化はされていません — プラグインはファイルの読み書きやネットワークリクエストを行うことができ、（Python Console プラグインのような極端な例では）あなたが入力した任意のコードを実行することさえできます。信頼できるプラグインのみをインストールしてください：上記の公式コレクション、または独自に信頼性を確認したプラグインリポジトリ/作者のものです。問題の診断中にプラグインの関与を切り分けたい場合、`--safe` モード（§5）が問題がプラグイン関連かどうかを確認する最も速い方法です。

-----

## 9. プラグインのライセンス

MoleditPy 5 本体は LGPL-3.0-or-later です。公開 API を使う独立したプラグインは、プロプライエタリを含め、作者が独自にライセンスを選べます。この許可は、本体からコピーしたコードや、第三者のライブラリ・モデル・データのライセンスを変更するものではありません。

各プラグインのライセンスと依存関係の通知を確認してください。保守中の公式プラグインは、ソースと依存関係の条件が許すものを個別に移行しています。コレクション内の除外対象と過去の版には従来の条件が適用されます。LGPL の配布物には `LICENSE` と `COPYING` の両方を含め、`LICENSING.md` で適用範囲を説明します。本体の[ライセンス方針](https://github.com/HiroYokoyama/python_molecular_editor/blob/main/LICENSING.md)も参照してください。

-----

## 10. 関連ページ

- [プラグインでできること](https://github.com/HiroYokoyama/moleditpy-plugins/wiki/What-You-Can-Do-with-Plugins-JP) — 代表的なユースケースと公式プラグインの課題・解決策一覧
- [moleditpy-plugins wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki) — すべての公式プラグインの全カタログ
- [Command-Line Options](./Command-Line-Options-JP) — `--safe` と `--install-plugin` の詳細
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues-JP) — 読み込みに失敗したプラグインの診断
- `docs/PLUGIN_DEVELOPMENT_MANUAL_V5.md`（メイン app リポジトリ）— プラグイン開発者向け

[セキュリティとプラグインの信頼](./Security-and-Trust-JP)
