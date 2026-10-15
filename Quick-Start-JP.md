# クイックスタート: MoleditPy のインストールと起動

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Quick-Start)

初めて使う場合はこのページから始めてください。**Python 3.9～3.14** と GUI を表示できるデスクトップ環境が必要です。Python がまだない場合は、先に [Python と pip のインストール](./Installing-Python-and-pip-JP) を確認してください。


## 目次

- [インストール方法を選ぶ](#インストール方法を選ぶ)
- [Windows: PowerShell](#windows-powershell)
- [macOS / Linux: ターミナル](#macos--linux-ターミナル)
- [インストーラーで行うこと](#インストーラーで行うこと)
- [起動を確認する](#起動を確認する)
- [更新と削除](#更新と削除)
- [うまくいかない場合](#うまくいかない場合)

## インストール方法を選ぶ

| 目的 | 方法 |
| --- | --- |
| Python 環境・プラグイン・パッケージ更新を使う | 以下の `moleditpy-installer`。OS に合う本体パッケージを自動で選びます |
| Python を設定せず Windows で使う | [Windows 単体版インストーラー](https://hiroyokoyama.github.io/python_molecular_editor/windows-installer/windows_installer-jp) |
| Python を設定せず Apple Silicon Mac で使う | [macOS 単体版バンドル](https://hiroyokoyama.github.io/python_molecular_editor/macos-installer/macos_installer-jp) |
| コンテナ環境で使う | [Docker](./Installation-with-Docker-JP)。GUI の表示接続は別途必要です |

Windows/macOS の単体版には Open Babel と pip が含まれません。追加の Python パッケージが必要なプラグインを使う場合は、Python を使うインストール方法を選んでください。

## Windows: PowerShell

環境を保存したいフォルダでターミナルを開き、順番に実行します。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install moleditpy-installer
.\.venv\Scripts\python.exe -m moleditpy_installer
.\.venv\Scripts\moleditpy.exe
```

環境内の Python を直接指定するので、アクティベーション用スクリプトのために PowerShell の実行ポリシーを変更する必要はありません。`py` だけが使える場合、最初の行を `py -m venv .venv` にしてください。作成したショートカットはこの環境を参照するため、環境フォルダを移動・削除しないでください。

## macOS / Linux: ターミナル

```bash
python3 -m venv .venv
.venv/bin/python -m pip install moleditpy-installer
.venv/bin/python -m moleditpy_installer
.venv/bin/moleditpy
```

Debian/Ubuntu では Qt 用に `sudo apt install libxcb-cursor0` が必要な場合があります。`venv` がないというエラーが出たら、ディストリビューションの Python venv パッケージを先に導入してください。macOS の python.org 版 Python では、Applications 内の **Install Certificates.command** を実行すると、ネットワークを使うプラグインで HTTPS 証明書を検証できます。

前提条件・Conda での方法・描画の問題については [Windows](./Installation-for-Windows-JP)、[macOS](./Installation-for-macOS-JP)、[Linux](./Installation-for-Linux-JP) の詳細手順を参照してください。

## インストーラーで行うこと

ターミナル内の対話画面で項目を選び、**Install** を押します。初期値はアプリケーションメニュー **オン**、`.pmeprj` 関連付け **オン**、デスクトップ **オフ**、ユーザー単位です。Python 環境を置き換えるものではなく、その環境を使うランチャーを作成します。

環境を有効化した後は、次の両方が使えます。

```bash
python -m moleditpy_installer
moleditpy-installer
```

**`python -m moleditpy_installer` を推奨します。** `moleditpy-installer` が `PATH` にない場合も、指定した Python で実行できます。インストールも同じ Python で `python -m pip install moleditpy-installer` と実行します。パッケージ名はハイフン、モジュール名はアンダースコアです。環境を有効化しない場合は、上記の明示的な Python パスを使ってください。

対話画面を使わない場合は `--no-tui` を付けます。`--desktop`、`--check`、`--exe-path`、`--uninstall` も利用できます。

```bash
python -m moleditpy_installer --check
python -m moleditpy_installer --no-tui --desktop
python -m moleditpy_installer --help
```

## 起動を確認する

環境内の `moleditpy` に `--version` を付けてバージョンを確認します。プラグインなしで本体を確認する場合は `--safe` で起動してください。

```bash
moleditpy --version
moleditpy --safe
```

この短い形式は、環境が有効、または実行ファイルが `PATH` にある場合に使います。それ以外は、Windows の `.\.venv\Scripts\moleditpy.exe`、macOS/Linux の `.venv/bin/moleditpy` に引数を付けてください。

セーフモードはすべてのプラグインの読み込みをスキップします。標準の 2D 描画・3D 変換・測定・出力は使用できます。プラグインを使う場合は通常起動してください。起動できたら、画像付きの [最初の分子を作る](./Your-First-Molecule-JP) に進みます。

## 更新と削除

同じ環境を有効化するか、その Python を明示的に指定します。

```bash
# Windows/macOS
python -m pip install --upgrade moleditpy moleditpy-installer
# Linux
python -m pip install --upgrade moleditpy-linux moleditpy-installer
# 環境やパスを変更したらランチャーを更新
python -m moleditpy_installer
```

環境を削除する前に、`python -m moleditpy_installer --uninstall` でランチャーと関連付けを解除してください。本体パッケージは削除されません。本体の削除には Windows/macOS で `python -m pip uninstall moleditpy`、Linux で `python -m pip uninstall moleditpy-linux` を使います。

## うまくいかない場合

| 症状 | 対処 |
| --- | --- |
| `moleditpy-installer` が認識されない | 選択した Python の `-m moleditpy_installer` を使う |
| `No module named moleditpy_installer` | その Python の `-m pip` で導入する。別の Python に入っている可能性があります |
| 本体が見つからない | `--check` で確認し、`--exe-path` に環境内の本体実行ファイルか Scripts/bin フォルダを指定する |
| クラッシュ・3D が空白 | `--safe` を試し、[トラブルシューティング](./Troubleshooting-Common-Issues-JP) へ。セーフモードは描画ドライバーの代わりにはなりません |
| Linux のパッケージ競合 | `moleditpy-linux` を使う。インストーラーは自動選択します |
