# よくある問題のトラブルシューティング

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Troubleshooting-Common-Issues)


## 目次

- [まず切り分ける](#まず切り分ける)
- [macOS でプラグインがインターネットに接続できない（CERTIFICATE_VERIFY_FAILED）](#macos-でプラグインがインターネットに接続できないcertificate_verify_failed)
- [初回起動が遅い](#初回起動が遅い)
- [3D ビューが表示されない、または起動時にクラッシュする](#3d-ビューが表示されないまたは起動時にクラッシュする)
- [プラグインが読み込めない、またはプラグインが起動時にアプリを壊した](#プラグインが読み込めないまたはプラグインが起動時にアプリを壊した)
- [Plugin Installer がグレーアウトする、またはインストールできない](#plugin-installer-がグレーアウトするまたはインストールできない)
- [ファイルのインポート/エクスポートの問題](#ファイルのインポートエクスポートの問題)
- [Linux: 3D 変換と Open Babel](#linux-3d-変換と-open-babel)
- [上級者向け/診断](#上級者向け診断)
- [関連ページ](#関連ページ)

## まず切り分ける

| 状況 | 最初の確認 |
| --- | --- |
| コマンドが見つからない | 同じ環境の `python -m pip` と `python -m moleditpy_installer` を使う |
| 通常起動だけ失敗する | `moleditpy --safe` と比較する。プラグインを読み込まない確認です |
| セーフモードでも描画が失敗する | GPU/Qt/OpenGL の手順へ。セーフモードでも 3D 描画は初期化します |
| 特定の分子だけ変換できない | 原子価・結合次数・電荷・選択したバックエンドを確認する |

報告には OS、Python と MoleditPy のバージョン、通常/セーフモードの差、最小の再現手順、端末のエラーを添えてください。個人情報や秘密の計算データは取り除いてください。

このページは、MoleditPy を日常的に使う中で遭遇しがちな問題 — 起動の遅さ、3D ビューやプラグインの不調、ファイルのインポート/エクスポート失敗 — を扱います。ヘッドレス環境や CI でのデバッグ、ログの有効化については、末尾の[上級者向け/診断](#上級者向け診断)セクションを参照してください。

## macOS でプラグインがインターネットに接続できない（`CERTIFICATE_VERIFY_FAILED`）

MoleditPy 本体は動くのに、インターネットを使うプラグイン（Plugin Installer、PubChem 検索、AI チャットなど）が `[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed` で失敗する場合は、Mac の python.org 版 Python にルート証明書が入っていません。**/Applications/Python 3.x** の **Install Certificates.command** をダブルクリックし、MoleditPy を再起動してください。詳細や、プロキシなどほかのネットワークの問題は [Python と pip のインストール › トラブルシューティング](./Installing-Python-and-pip-JP#トラブルシューティング) を参照してください。

## 初回起動が遅い

これは想定内の挙動で、自然に解消します。インストール直後（またはアップグレード直後）の最初の起動は、以降の起動よりも明らかに時間がかかることがよくあり、理由は独立した 2 つです。

1. **Matplotlib がフォントキャッシュを構築する。** マシン上で Matplotlib（NMR/MS/スペクトルアナライザーなど複数のプラグインで使用）が初めて動作するとき、インストール済みフォントをスキャンしてキャッシュを書き込みます。それに関するコンソールメッセージが表示されることがあります。これは一度だけ発生します。
2. **Python が大きなライブラリの `.pyc` バイトコードキャッシュをコンパイルする** — RDKit、PyVista/VTK について、インストール後や Python バージョン変更後に各ライブラリが最初にインポートされる際に発生します。

毎回の起動が遅いままの場合（初回だけでなく）はこの問題ではありません — その場合は次のセクションの 3D/OpenGL 関連の遅延や失敗を参照してください。

## 3D ビューが表示されない、または起動時にクラッシュする

MoleditPy の 3D パネルは起動時に直接構築され、基盤となる OpenGL コンテキストや VTK のレンダリングバックエンドが初期化できない場合のフォールバックはありません。典型的な原因は、GPU ドライバがない、適切な GL サポートのないヘッドレス/リモートデスクトップセッション、Linux 上で壊れた Mesa/グラフィックドライバのインストールなどです。この場合、アプリ内の丁寧なエラーメッセージではなく、ターミナルに VTK/OpenGL のトレースバックが表示される即時クラッシュとして現れます。

確認すべき点。

- **Linux では**、Mesa/OpenGL のユーザースペースドライバがインストールされていること（ディストロに応じた `libgl1-mesa-dev` 等）、GPU/ソフトウェアレンダリングの経路がまったくない環境で実行しようとしていないことを確認してください。リモートセッション（VNC/RDP/X 転送）は適切な GLX サポートを欠くことがあります — ローカルセッションが最も信頼できる環境です。
- **Wayland セッションの場合**（`echo $XDG_SESSION_TYPE` が `wayland` を返す）、Qt を X11 プラットフォームプラグインに固定してみてください：`QT_QPA_PLATFORM=xcb moleditpy`。これとは別に、`glxinfo | grep "OpenGL version"` が 3.2 未満を報告する場合（ソフトウェアレンダリング（llvmpipe）、仮想マシン、VNC、WSLg でよくあります）は `MESA_GL_VERSION_OVERRIDE=3.2 MESA_GLSL_VERSION_OVERRIDE=150 moleditpy` を試してください。両者は原因が異なる独立したもので、WSLg やソフトウェアレンダリングで Wayland デスクトップを動かす仮想マシンでは両方同時に必要です。この書き方ではその1回の起動にしか適用されないので気軽に試せます。必要なものが分かったら `~/.bashrc` や `.desktop` の `Exec=` 行に書いて恒久化してください。ただし上記のチェックで該当したものだけを設定してください — Mesa の変数は報告バージョンを*固定*するため、正常なドライバでは逆に機能を落とします。
- 特定の**高度な 3D 表示スタイルやエフェクト**（PBR、SSAO、EDL、Depth Peeling — 公式の Advanced Rendering/Cube File Viewer Advanced プラグインが追加するもの）でのみクラッシュする場合は、まず組み込みのスタイル（Ball & Stick、CPK、Wireframe、Stick）に切り替えて、問題が基本の VTK パイプラインにあるのかそれらのエフェクトにあるのかを切り分けてください。
- クラッシュがそもそもグラフィック関連かどうかを確認するには、`QT_QPA_PLATFORM=offscreen` を設定して起動してみてください（下記[Qt platform plugin のエラー](#qt-platform-plugin-のエラーヘッドレスsshまたは-ci)参照）。それで問題なく起動するなら、問題は MoleditPy ではなくディスプレイ/OpenGL の設定に固有のものです — ただしこのモードには表示されるウィンドウがないため、原因の切り分けにしか使えず、通常のデスクトップ利用の回避策にはならない点に注意してください。

## プラグインが読み込めない、またはプラグインが起動時にアプリを壊した

**Plugin > Plugin Manager...** を開き、**Status** 列を確認してください。

| ステータス | 意味 |
| --- | --- |
| **Loaded**（緑） | 正常動作中。 |
| **No Entry Point**（灰） | プラグインファイルに `initialize()`、`run()`、`autorun()` のいずれもない — プラグイン自体の設計上または誤りにより、何も起きていません。 |
| **Pending**（灰） | このダイアログでインストールされ、まだ読み込まれていません。ダイアログを閉じたとき、または **Reload Plugins** で読み込まれます（5.3.3 以降）。 |
| **Error (Init): ...** / **Error (Autorun): ...**（赤） | 起動時にプラグインの `initialize()`/`autorun()` が例外を投げました。メッセージはそのセルに表示され、完全なトレースバックはログ（コンソール、または有効化していればログファイル — [ログファイルとデバッグログ](#ログファイルとデバッグログ)参照）に書き込まれます。 |
| *（表に現れない）* | ファイルが import 自体に失敗するプラグイン（構文エラー、必須のサードパーティパッケージが見つからない、など）は、この表にはまったく現れません — 捕捉されて警告としてログに記録され、静かにスキップされます。プラグインが表示されるはずなのに表示されない場合は、コンソール出力やログファイルで `Failed to load plugin ...` という警告を確認してください。 |

同じダイアログの **Reload Plugins** は、再起動せずにすべてを再スキャン・再実行します — プラグインファイルをその場で修正した後に便利です。

プラグインの失敗が深刻で、Plugin Manager に到達する前に MoleditPy 自体がクラッシュしてしまう場合は、以下で起動してください。

```bash
moleditpy --safe
```

これによりすべてのプラグインの読み込みがスキップされ（プラグインファイルは1つも読み取られません）、動作するアプリに戻ることができます。問題のプラグインを `~/.moleditpy/plugins/` から削除・調査し（動作するセッションに到達できるなら **Open Plugin Folder** 経由でも可）、通常どおり再起動してください。セーフモードの詳細は [Using Plugins](./Using-Plugins-JP) と [Command-Line Options](./Command-Line-Options-JP) を参照してください。

## Plugin Installer がグレーアウトする、またはインストールできない

Plugin Installer プラグイン経由でプラグインがグレーアウトしていたりインストールできなかったりする場合、最も可能性が高いのは以下のいずれかです。

| 原因 | 意味 |
| --- | --- |
| `supported_moleditpy_version` | プラグインが宣言するメイン app のバージョン範囲を、インストール済みの MoleditPy が満たしていません。 |
| `supported_python_version` | 同様に、あなたの Python インタプリタについてです。 |
| `supported_os` | 一部のプラグインは、バックエンドが実際に動作できる OS に制限されています — 例えば PySCF Calculator プラグインは macOS/Linux/WSL のみを挙げています。これは PySCF 自体が Windows へのインストールが不安定であることが文書化されているためです。 |
| Python の依存関係が不足 | Installer は各プラグインの宣言済み依存関係を確認し、プラグインのファイル自体は正常にインストールされても、実際に機能する前に自分で実行すべき「Copy install command」（例: `python -m pip install pyscf geometric`）を提示します。 |
| SHA-256 の不一致 | ダウンロードしたファイルとレジストリに記録されたハッシュが一致しない場合、インストールは完全にブロックされます — これは、レジストリに記録されたレビュー済みバージョンと異なるファイルのインストールを防ぐための確認です。たいていはダウンロードの破損か、レジストリのローカルコピーが古いことが原因なので、もう一度試してください。 |

## ファイルのインポート/エクスポートの問題

| 症状 | 想定される原因 | 対処 |
| --- | --- | --- |
| `.mol`/`.sdf` を開くと **MOL Import Error** ダイアログが出る | ファイルが破損している、手動編集で不正な状態になっている、または実際は MOL/SDF ファイルではない | 元のソフトからファイルを再エクスポートする。拡張子が実際の内容と一致しているか確認する |
| ステータスバーに **Invalid SMILES** / **Invalid InChI** と出る | 入力した文字列が RDKit の規則でパースできない | 文字列を再確認する。これはポップアップではなくステータスバー表示なので見逃しやすい |
| `.pmeprj` を開くと **「This file is not a valid PME Project format.」** と出る | ファイルが MoleditPy のプロジェクトファイルでない、または `"format"` マーカーが変更されている | 本物の `.pmeprj` を開いているか確認する。`"version"` フィールドの不一致は失敗せず警告付きで読み込まれる |
| `.pmeraw` ファイルが開けない、または開くのが不安 | これはレガシーな Python pickle 形式です。MoleditPy は埋め込まれたコードを拒否し、そのようなファイルは「無効なプロジェクトファイル形式」として報告されます | 自分が作成した `.pmeraw` ファイルのみを開く。他者と共有するものには `.pmeprj` を使う |
| `.xyz` をインポートすると **Import XYZ Charge** ダイアログが出る | 幾何情報だけでは RDKit が電荷 0 で結合を自動決定できなかった | 正しい分子全体の電荷を入力するか、**Skip chemistry** をクリックして距離ベースの結合推定にフォールバックする |

MoleditPy が読み書きできる全形式と、各プラグインが追加する形式については [File Formats and Import/Export](./File-Formats-and-Import-Export-JP) を参照してください。

## Linux: 3D 変換と Open Babel

MoleditPy 5 は Windows・macOS・Linux で同じ `moleditpy` パッケージを使用します。Python 3.9〜3.14 に対応し、GUI は PySide6-Essentials を使用します。Open Babel は本体の依存関係にも同梱ライブラリにも含まれません。既存の Linux 環境では `moleditpy-linux` と `openbabel-wheel` を削除してから統合パッケージを導入してください。本体の変換は RDKit と Direct フォールバックを使い、追加の最適化エンジンは別プラグインで導入します。

## 上級者向け/診断

このページの残りの部分は、ヘッドレス環境、CI、ログを使ったデバッグ向けです。ほとんどのユーザーには不要です。

### Qt platform plugin のエラー（ヘッドレス/SSH、または CI）

ディスプレイの接続されていない SSH セッション、コンテナ、CI ランナー上で `moleditpy` を実行すると、Qt の既定のプラットフォームバックエンド（Linux では `xcb`）が初期化できず、PySide6 は Qt platform plugin に関するエラーで起動に失敗します。以下を設定してください。

```bash
export QT_QPA_PLATFORM=offscreen
moleditpy
```

`QT_QPA_PLATFORM` は MoleditPy 自身のコードでは一切読み取られていません — `moleditpy` の Python コードが動く前に Qt 自体が消費する環境変数であり、CLI フラグではなく環境変数として設定しなければならない理由もそこにあります。これが `MOLEDITPY_HEADLESS=1`（自動実行がクリックを待って止まらないよう、MoleditPy 自身のブロッキングなエラー/警告ダイアログも追加で抑制します）とどう組み合わさるかは [Command-Line Options](./Command-Line-Options-JP) を参照してください。

`QT_QPA_PLATFORM=offscreen` は、表示されるウィンドウが一切ない完全にヘッドレスなプロセスになる点に注意してください — これは自動化/テスト用であり、通常のデスクトップセッションで「ウィンドウが表示されない」問題の解決策ではありません。

### ログファイルとデバッグログ

既定では、MoleditPy はコンソール（`stdout`）にのみ `INFO` レベルでログを出力します。セッションをまたいでログを残すには、**Settings > Settings... > Other** タブを開いてください。

- **Save log to file (~/.moleditpy/moleditpy.log)** — チェックすると、`~/.moleditpy/moleditpy.log` にもログが書き込まれます。ローテーションされるログで、1 ファイルあたり 1 MiB を上限に 3 世代のバックアップを保持するため（`moleditpy.log`、`moleditpy.log.1`、`.2`、`.3`）、無制限には肥大化しません。
- **Enable DEBUG level logging** — ログレベルを `INFO` からより詳細な `DEBUG` に引き上げます（バグ報告時に有用です）。

どちらの設定も起動時に一度だけ `~/.moleditpy/settings.json` から読み取られます — トグルの変更は次回の起動から反映され、即座には反映されません。

`ERROR`/`CRITICAL` レベルのログレコード（未捕捉の例外を含む）はすべて、非ブロッキングの **MoleditPy — Error** ダイアログ（メッセージと **Show Details...** によるトレースバック付き）をポップアップします。ただし次の場合を除きます。`MOLEDITPY_HEADLESS=1` で実行している場合（ダイアログは完全に無効化されます）、同じエラーが直近 10 秒以内に既にダイアログを表示済みの場合（高速に繰り返すエラーでスパムにならないよう重複排除されます）、その瞬間に別のモーダルダイアログが既にアクティブな場合。

## 関連ページ

- [Command-Line Options](./Command-Line-Options-JP) — `--safe`、`MOLEDITPY_HEADLESS`、`QT_QPA_PLATFORM`
- [Using Plugins](./Using-Plugins-JP) — インストール、削除、セーフモードでの復旧
- [File Formats and Import/Export](./File-Formats-and-Import-Export-JP) — MoleditPy が読み書きできる全形式
- [Installation for Linux](./Installation-for-Linux-JP) / [Windows](./Installation-for-Windows-JP) / [macOS](./Installation-for-macOS-JP) / [with Docker](./Installation-with-Docker)

## Qt バインディングの警告

以前の環境に `QT_API=pyqt6` が残っていても、MoleditPy 5 は Qt アダプターの読み込み前に自身のプロセス内で `pyside6` を選択します。PyVista と本体のウィジェットを同じバインディングに揃え、OS 全体の永続的な環境変数は変更しません。古いバインディングへのフォールバック警告が残る場合は、本体を更新してください。

## Ubuntu: xcb ライブラリと描画方式

`libxcb-cursor.so.0` が見つからない場合は、`sudo apt install libxcb-cursor0` で対応ライブラリを導入してください。他の `.so` 名が出る場合は、そのライブラリを提供する OS パッケージも必要です。

Wayland 側で表示できない場合は、その起動だけ `QT_QPA_PLATFORM=xcb moleditpy` を試せます。X11/XWayland と xcb の依存ライブラリは別途必要です。`MESA_GL_VERSION_OVERRIDE` と `MESA_GLSL_VERSION_OVERRIDE` は機能を追加する設定ではなく、標準の起動設定には含めません。
