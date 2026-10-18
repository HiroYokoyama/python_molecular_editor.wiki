# 力場の選択: MMFF (94/94s) と UFF

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Tips-for-force-field-selection-in-3D-optimization)

**Optimize 3D** を実行する際は、分子のエネルギーを計算するための力場を選択します。このページでは MMFF と UFF を比較し、分子に合った選択ができるようにします。


## 目次

- [力場を選ぶ基準](#力場を選ぶ基準)
- [最適化後に確認すること](#最適化後に確認すること)
- [力場を選択する場所](#力場を選択する場所)
- [バックエンドと対応する力場](#バックエンドと対応する力場)
- [関連ページ](#関連ページ)
- [画像で確認](#画像で確認)

## 力場を選ぶ基準

| 方法 | 用途と制限 |
| --- | --- |
| MMFF94s / MMFF94 | パラメータがある有機分子の構造緩和。元素だけでなく原子タイプ・結合・電荷も適用可否に影響します |
| UFF | より広い元素範囲を対象とする選択肢。ただし、すべての金属錯体・配位環境で妥当な結果を保証しません |

MoleditPy の RDKit 側の初期値は MMFF94s です。MMFF94 と MMFF94s はパラメータの異なる変種であり、後者を一般的な「失敗しない版」や厳密な平面拘束と解釈しないでください。どちらも最適化結果を確認します。

RDKit は `MMFFHasAllMoleculeParams` と `UFFHasAllMoleculeParams` でパラメータの有無を確認できます。パラメータがあることと、研究対象に対する精度が検証されていることは別です。[RDKit の公式リファレンス](https://www.rdkit.org/docs/source/rdkit.Chem.rdForceFieldHelpers.html) を参照してください。

## 最適化後に確認すること

- 原子間の重なり、結合長、角度、意図した R/S・E/Z。
- 力場と計算条件。同じ条件で計算していないエネルギーを直接比較しないこと。
- 自由な最適化か拘束付きか。拘束で保持した構造が、拘束を外しても安定とは限りません。

## 力場を選択する場所

力場・バックエンドの選択は **Settings > 3D Optimization Settings**（**Optimize 3D** ボタンおよび `Ctrl+L` のデフォルトを設定）と、**3D Edit > Constrained Optimization...**（実行ごとの「Force Field」ドロップダウン。デフォルトは Settings の値）の 2 箇所で行えます。**Optimize 3D** ボタンを右クリックすると、デフォルト設定を変更せずに別の手法で一度だけ実行できます。詳細はユーザーマニュアルの [3D 構造の最適化](./User-Manual-JP#52-3d-構造の最適化) を参照してください。

## バックエンドと対応する力場

| バックエンド | 利用できる力場 |
| :--- | :--- |
| **RDKit**（常に利用可能） | MMFF94s（デフォルト）、MMFF94、UFF |
| **Open Babel**（任意の依存関係） | MMFF94s、MMFF94、UFF、**GAFF**（General Amber Force Field）、**Ghemical** |
| **プラグイン** | インストールされたプラグインが独自の最適化手法を提供する場合、上記2つのメニューで組み込みの力場と並んで表示されます。 |

> MoleditPy 5 は Windows・macOS・Linux のすべてで同じ `moleditpy` パッケージと公式 Open Babel wheel を使用します。Python 3.10–3.14 が必要です。既存の Linux 環境を更新する場合は、先に `moleditpy-linux` と `openbabel-wheel` を削除してから `moleditpy` をインストールしてください。両方のネイティブライブラリを使うプラグインやスクリプトでは、RDKit を Open Babel より先に読み込んでください。逆順ではネイティブクラッシュが発生することがあります。

MMFF94/MMFF94s のパラメータが対応していない元素（多くの遷移金属など）を分子が含んでいてセットアップに失敗した場合、MoleditPy はクラッシュせずに自動的に UFF へフォールバックします。そのような分子を継続して扱う場合は、最初から UFF を選んでおくのがよいでしょう。

## 関連ページ

- [User Manual](./User-Manual-JP#52-3d-構造の最適化) — 3D 構造最適化の文脈での説明
- [Tips for 3D editing](./Tips-for-3D-editing-JP)
- [Tips for 2D to 3D conversion](./Tips-for-2D-to-3D-conversion-JP)
- [Installation for Linux](./Installation-for-Linux-JP) — Linux で GAFF/Ghemical が使えない理由

## 画像で確認

![Constrained Optimization: MMFF94s and dihedral target](images/constrained-optimization.png)

画像はエタン（C2H6）の独立した拘束例です。H–C–C–H の二面角を 0° に設定しています。力場の選択と幾何拘束は別の設定です。具体的な作成・測定手順は [3D 編集の例2](./Tips-for-3D-editing-JP) を参照してください。
