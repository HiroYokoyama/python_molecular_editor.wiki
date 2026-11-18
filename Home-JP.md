# MoleditPy Wiki

MoleditPy 5 は PySide6 を使い、Installer 4.x は全 OS で同じ MoleditPy パッケージを導入してショートカットと関連付けを作成します。旧 PyQt6 プラグインは対応する PySide6 版へ更新してください。

[English](./Home) · [日本語](./Home-JP)

2D で分子を描き、3D 座標を作成・測定・編集し、計算ソフトへ出力するためのガイドです。初めて使う場合はクイックスタート、導入済みなら画像付き入門へ進んでください。

MoleditPy の導入とショートカットの設定は次の 2 行です。仮想環境は必要に応じて使えます。

```bash
python -m pip install moleditpy-installer
python -m moleditpy_installer
```

| やりたいこと | ガイド |
| --- | --- |
| インストールする | [クイックスタート](./Quick-Start-JP) |
| まず操作を試す | [最初の分子を作る](./Your-First-Molecule-JP) |
| 原子を動かし、ねじれ角を保つ | [3D 編集と拘束](./Tips-for-3D-editing-JP) |
| 立体配置を確認する | [R/S・E/Z](./Stereochemistry-JP) |
| 保存形式を選ぶ | [ファイル形式](./File-Formats-and-Import-Export-JP) |
| 起動や変換で困った | [トラブルシューティング](./Troubleshooting-Common-Issues-JP) |

![2D 図と生成した 3D 構造](images/tutorial-benzene-3d.png)

*標準機能だけで描画から 3D 変換へ。画像付き入門で順番に試せます。*

## はじめに

- [クイックスタート](./Quick-Start-JP)
- [最初の分子を作る・画像付き](./Your-First-Molecule-JP)
- [Python と pip](./Installing-Python-and-pip-JP)

## インストールと起動

- [Windows](./Installation-for-Windows-JP)
- [macOS](./Installation-for-macOS-JP)
- [Linux](./Installation-for-Linux-JP)
- [Docker](./Installation-with-Docker-JP)
- [Windows ショートカット](./Shortcut-Windows-JP)
- [macOS ランチャー](./Shortcut-MacOS-JP)
- [Linux ランチャー](./Shortcut-Linux-JP)

## 基本操作とリファレンス

- [ユーザーマニュアル](./User-Manual-JP)
- [キーとマウス操作](./Keyboard-Shortcuts-JP)
- [ファイル形式と出力](./File-Formats-and-Import-Export-JP)
- [R/S と E/Z](./Stereochemistry-JP)
- [コマンドライン](./Command-Line-Options-JP)

## 3D 構造の作成と編集

- [2D から 3D への変換](./Tips-for-2D-to-3D-conversion-JP)
- [測定・編集・拘束](./Tips-for-3D-editing-JP)
- [力場の選択](./Tips-for-force-field-selection-in-3D-optimization-JP)
- [ダミー・ゴースト原子](./Tips-for-working-with-Dummy-Atoms-JP)
- [5 価の炭素を作る](./Building-Pentavalent-Carbon-JP)

## プラグインと困ったとき

- [プラグインの導入と管理](./Using-Plugins-JP)
- [トラブルシューティング](./Troubleshooting-Common-Issues-JP)
- [Raspberry Pi の起動問題](./Troubleshooting-Launch-Issues-on-Raspberry-Pi-JP)

## プラグインと関連資料

- [Plugin Explorer](https://hiroyokoyama.github.io/moleditpy-plugins/explorer/)
- [Plugin wiki](https://github.com/HiroYokoyama/moleditpy-plugins/wiki)
- [Website](https://hiroyokoyama.github.io/python_molecular_editor/)
- [Source and issue tracker](https://github.com/HiroYokoyama/python_molecular_editor)
- [Published manual](https://hiroyokoyama.github.io/python_molecular_editor/manual/manual-JP)
- [Introduction video](https://www.youtube.com/watch?v=ccWn9psgBlM)
- [PySCF Calculator video](https://www.youtube.com/watch?v=Iwm9JFXpXE4)

作者: HiroYokoyama。ライセンス: LGPL-3.0-or-later。プラグインは別途導入します。セーフモードでは読み込みません。

[セキュリティとプラグインの信頼](./Security-and-Trust-JP)
