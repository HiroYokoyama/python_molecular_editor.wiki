# Raspberry Pi での起動トラブルシューティング

[ホーム](./Home-JP) · [クイックスタート](./Quick-Start-JP) · [画像付き入門](./Your-First-Molecule-JP) · [English](./Troubleshooting-Launch-Issues-on-Raspberry-Pi)

Raspberry Pi (Raspberry Pi OS) 環境において、`moleditpy` が起動直後にクラッシュする、または画面が表示されない場合の原因と対処法です。本ガイドは **[Installation for Linux](./Installation-for-Linux-JP)**（`moleditpy-linux` パッケージ）でインストールしていることを前提としています。現時点では、アプリ側が Raspberry Pi の GPU/ドライバを自動検出して以下の回避策を適用することはないため、手動での設定が必要です。


## 目次

- [発生する現象](#発生する現象)
- [原因](#原因)
- [解決策](#解決策)
- [(開発者向け) コードレベルでの修正](#開発者向け-コードレベルでの修正)
- [関連ページ](#関連ページ)
- [設定を固定する前の切り分け](#設定を固定する前の切り分け)

## 発生する現象

アプリケーション起動時に以下のエラーログが出力され、異常終了する。

1.  **X Window 関連のエラー**
    ```text
    X Error of failed request: BadWindow (invalid Window parameter)
    Major opcode of failed request: 12 (X_ConfigureWindow)
    ```
2.  **シェーダー (OpenGL) 関連のエラー**
    ```text
    vtkShaderProgram ... error: syntax error, unexpected NEW_IDENTIFIER
    attempt to add attribute without a program for attribute ndCoordIn
    Couldn't build the shader program for resolving msaa.
    ```

## 原因

Raspberry Pi のグラフィックスドライバ (VC4/V3D) と、描画ライブラリ (VTK/Qt) の互換性および設定の問題です。

1.  **OpenGLバージョンの不一致:** アプリケーションが要求するアンチエイリアス処理 (MSAA) に必要なシェーダー機能 (`sampler2DMS`) を、Raspberry Pi のドライバがデフォルト設定ではサポートしていない、あるいはバージョンの申告が低いために発生します。
2.  **ウィンドウシステム:** Raspberry Pi OS (Bookworm以降) の Wayland 環境下で、Qt が XWayland を介してウィンドウを操作する際にタイミングの問題が発生しています。

## 解決策

起動時に以下の環境変数を設定することで、これらの制限を回避して起動できます。

### 方法1: ターミナルで一時的に実行する場合

以下のコマンドを順に入力してから `moleditpy` を起動してください。

```bash
export QT_QPA_PLATFORM=xcb
export MESA_GL_VERSION_OVERRIDE=3.2
export MESA_GLSL_VERSION_OVERRIDE=150
moleditpy
```

  * `QT_QPA_PLATFORM=xcb`: Qtに対して、WaylandではなくX11バックエンドを強制的に使用させます。
  * `MESA_GL_...`: OpenGL 3.2 / GLSL 1.50 をサポートしているようにドライバに振る舞わせ、シェーダーのコンパイルエラーを回避します。

### 方法2: 起動用スクリプトを作成する場合 (推奨)

毎回入力するのが手間な場合は、以下の内容で起動スクリプト (例: `run_moleditpy.sh`) を作成してください。

```bash
#!/bin/bash
export QT_QPA_PLATFORM=xcb
export MESA_GL_VERSION_OVERRIDE=3.2
export MESA_GLSL_VERSION_OVERRIDE=150
moleditpy
```

実行権限を付与して使用します。

```bash
chmod +x run_moleditpy.sh
./run_moleditpy.sh
```

-----

## (開発者向け) コードレベルでの修正

環境変数を設定せずに動作させるためには、アプリケーションコード側で **マルチサンプリング (MSAA) を無効化** することを推奨します。

Raspberry Pi などの組込みGPUでは MSAA の負荷が高く、サポートも限定的であるため、これを無効にすることで `MESA_...` の環境変数オーバーライドが不要になります。

**修正例 (Python/VTK):**

```python
# vtkRenderWindow に対して設定を行う
render_window.SetMultiSamples(0)
```

※ `QT_QPA_PLATFORM=xcb` については、環境によっては依然として必要な場合があります。

## 関連ページ

- [Installation for Linux](./Installation-for-Linux-JP)
- [Troubleshooting Common Issues](./Troubleshooting-Common-Issues-JP) — 他のプラットフォームでの OpenGL/VTK や Qt platform plugin の問題
## 設定を固定する前の切り分け

まず通常起動と `moleditpy --safe` を比較します。両方で同じシェーダーエラーが出るなら、プラグインよりも描画環境を調べます。`QT_QPA_PLATFORM=xcb` と Mesa の変数は別の問題に対する設定なので、一度に固定せず必要なものを確認します。

一回だけ試す場合は `QT_QPA_PLATFORM=xcb MESA_GL_VERSION_OVERRIDE=3.2 MESA_GLSL_VERSION_OVERRIDE=150 moleditpy --safe` のようにコマンドの前へ変数を置きます。これはドライバーの実際の機能を追加するものではありません。元に戻すには変数を付けずに新しいターミナルで起動します。上の `export` を同じシェルで実行した場合は、そのシェルにも設定が残ることに注意してください。
