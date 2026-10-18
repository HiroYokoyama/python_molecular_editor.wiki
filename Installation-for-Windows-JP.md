# Windows へのインストール

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Installation-for-Windows)

alpha 版の本体は `python -m pip install MoleditPy==5.0.0a1` で導入できます。MoleditPy 5 対応のショートカット用ヘルパーは PyPI 未公開です。以下のヘルパー手順は移行ブランチを明示して導入するため Git が必要です。ショートカットが不要なら本体だけで起動できます。


## 目次

- [コマンドと Python 環境](#コマンドと-python-環境)
- [方法 A: moleditpy-installer（推奨）](#方法-a-moleditpy-installer推奨)
- [方法 B: Conda 環境](#方法-b-conda-環境)
- [関連ページ](#関連ページ)

## コマンドと Python 環境

**`python -m moleditpy_installer` を推奨します。** `moleditpy-installer` も同じインストーラーを起動する有効なコマンドです。モジュール形式は実行ファイルの `PATH` に依存せず、指定した Python を使えます。導入も同じ環境で `python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"` と実行してください。

以下の `python` は導入先の Python を指します。macOS/Linux で環境を有効化していない場合は `python3` または環境内の Python を明示します。[クイックスタート](./Quick-Start-JP) に導入・設定の 2 行を掲載しています。仮想環境は任意の選択肢です。

MoleditPy は **Python 3.9〜3.14** に対応します。GUI は PySide6-Essentials を使い、Python 3.9 では Qt 6.9、それ以外では Qt 6.10〜6.11 を pip が自動選択します。

> **Python を使うのが初めての場合:** `python --version`（または `python3 --version`）が動かないときは、先に **[Python と pip のインストール](./Installing-Python-and-pip-JP)** を済ませてください。

Windows でのインストール方法は2通りサポートされています。

* **推奨: `moleditpy-installer`** — `moleditpy` パッケージのインストールに加えて、スタートメニュー/デスクトップのショートカット作成と `.pmeprj` ファイル関連付けの登録を行えます。下記の [方法 A](#方法-a-moleditpy-installer推奨) を参照してください。
* **Conda 環境を使う方法** — 手動で管理する環境です。依存関係のバージョンを厳密に固定したい場合や、すでに Conda を使っている場合に有用です。[方法 B](#方法-b-conda-環境) を参照してください。

-----

## 方法 A: moleditpy-installer（推奨）

1.  **Python パッケージのインストール**

    ターミナル（PowerShell、コマンドプロンプト、または Conda Prompt）を開いて実行します。

    ```powershell
    python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
    ```

    これにより `moleditpy` パッケージ（Windows/macOS 向けビルド）が依存関係として自動的にインストールされます。

2.  **インストーラーの実行**

    ```powershell
    python -m moleditpy_installer
    ```

    対話的なターミナルではTUIが開き、インストールする構成要素（デスクトップショートカット、アプリケーションメニュー項目、`.pmeprj` ファイル関連付け）とスコープ（ユーザー単位またはシステム全体）を選んで **Install** を押します。既定値は、デスクトップショートカット**オフ**、スタートメニュー項目**オン**、ファイル関連付け**オン**、ユーザー単位スコープです。

    スクリプトからの非対話的なインストールでは、明示的なフラグを指定して TUI を回避します。

    ```powershell
    python -m moleditpy_installer --no-tui        # 既定値でインストール
    python -m moleditpy_installer --desktop       # デスクトップショートカットも作成
    # 管理者として実行したプロンプトから、システム全体にインストールする場合:
    python -m moleditpy_installer --system
    ```

3.  **起動**

    ```powershell
    moleditpy
    ```

4.  **アップグレード**

    ```powershell
    python -m pip install MoleditPy==5.0.0a1
python -m pip install "moleditpy-installer @ git+https://github.com/HiroYokoyama/python_molecular_editor_installer.git@migrate/unified-moleditpy-5#subdirectory=moleditpy-installer"
    ```

5.  **アンインストール**

    ```powershell
    python -m moleditpy_installer --uninstall
    python -m pip uninstall moleditpy
    ```

    `moleditpy-installer --uninstall` が削除するのはショートカットとファイル関連付けだけです。アプリケーション本体は `python -m pip uninstall moleditpy` で削除します。

オプションの一覧（`--check`、`--version`、`--help`）は [moleditpy-installer の README](https://github.com/HiroYokoyama/python_molecular_editor_installer) を、ショートカットとファイル関連付けを手動で設定したい場合は **[Shortcut (Windows)](./Shortcut-Windows-JP)** を参照してください。

-----

## 方法 B: Conda 環境

この手順は、開発環境と必要なライブラリのバージョンをできるだけ忠実に再現することで、GUI アプリケーションで問題になりがちなライブラリの互換性を確保することを狙ったものです。

### 前提条件

* Anaconda または Miniconda が PC にインストールされていること。


### ステップ 1: 新しい Conda 環境の作成と有効化

まず、moleditpy 専用のクリーンな仮想環境を作成します。

1. Conda Prompt を開く  
   Windows のスタートメニューから「Anaconda Prompt」または「Miniconda Prompt」を探して起動します。  
2. 新しい環境を作成する  
   対応する Python のバージョン（例: 3.12）を指定して、moleditpy-env という名前の環境を作成します。  
   ```powershell
   conda create -n moleditpy-env python=3.12
   ```

   * Proceed (\[y\]/n)? と尋ねられたら、y を入力して Enter を押します。  
3. 作成した環境を有効化する  
   これ以降の操作はすべてこの新しい環境の中で行います。  
   ```powershell
   conda activate moleditpy-env
   ```
   コマンドプロンプトの行頭が (moleditpy-env) で始まることを確認してください。

### ステップ 2: moleditpy のインストール

必要な依存関係が揃ったら、pip で moleditpy 本体をインストールします。

1. pip で moleditpy をインストールする  
   有効化した conda 環境で以下を実行します。  
   ```powershell
   python -m pip install MoleditPy==5.0.0a1
   ```
   依存パッケージは MoleditPy の指定範囲に従って pip に解決させます。古い固定バージョンを別の Python に適用せず、導入後に次で整合性を確認してください。
   ```powershell
   python -m pip check
   ```

### ステップ 3: moleditpy の起動

インストールが完了したら、GUI アプリケーションとして moleditpy を起動します。初回起動には時間がかかることがあります。

1. 起動コマンドを実行する  
   （moleditpy-env を有効化した）コマンドプロンプトで以下を実行します。  
   ```powershell
   moleditpy
   ```
   moleditpy の GUI ウィンドウが表示されれば、環境構築は成功です。インストールされたバージョンは `moleditpy --version` で確認できます。

### アップグレードとアンインストール（Conda の方法）

```powershell
conda activate moleditpy-env
python -m pip install MoleditPy==5.0.0a1
```

環境ごと削除する場合（moleditpy と固定したすべての依存関係も一緒に削除されます）。

```powershell
conda deactivate
conda env remove -n moleditpy-env
```

この環境の中で `moleditpy-installer` を実行してショートカットやファイル関連付けを作成した場合は、先に `moleditpy-installer --uninstall` を実行してください。アンインストールコマンドの実行には `moleditpy-installer` がパス上で解決できる必要があるためです。

## 関連ページ

- [Shortcut (Windows)](./Shortcut-Windows-JP) — ショートカットとファイル関連付けを手動で作成する
- [Installation for macOS](./Installation-for-macOS-JP) / [Linux](./Installation-for-Linux-JP) / [with Docker](./Installation-with-Docker-JP)
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues-JP)
