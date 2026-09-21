# プラグインでできること：代表的なユースケースとおすすめプラグイン

MoleditPy には、量子化学計算の入力作成、計算後解析、AI 分子アシスタント、周期的スラブモデリング、論文用レイトレーシング描画まで、**全 78 個の公式プラグイン**が揃っています。

本ガイドは次の2部構成です：
- **第1部：代表的なユースケースとおすすめワークフロー** — 目的ごとのプラグイン組み合わせ実践例
- **第2部：全 78 プラグイン対応 課題・解決策一覧表** — 「〜したい」という目的から最適なプラグインを引く完全インデックス

---

## 第1部：代表的なユースケースとおすすめワークフロー

### ユースケース 1: DFT 計算の準備・実行・解析（ORCA / Gaussian / PySCF）
**シナリオ**: 目的の分子や錯体を 2D/3D で描き、構造最適化、IR 振動解析、分子軌道可視化、NICS 芳香属性評価までを行いたい。

* **推奨ツールチェーン**:
  1. **構造最適化（前処理）**: 高コストな DFT 計算の前に、**`xtb_optimizer`**（GFN2-xTB）または **`pmeff_plugin`** で高速に妥当な初期構造へ最適化。
  2. **電荷・スピンの確認**: **`charge_editor`** を開き、分子全体の形式電荷とスピン多重度をチェック。
  3. **入力ファイル作成**:
     - ORCA の場合: **`orca_input_generator_pro`**（各種汎関数・基底関数、溶媒モデル CPCM/SMD、分散力補正を GUI で設定）。芳香属性を計算する場合は、先に **`nics_placer`** を起動して環中心に Bq ゴースト原子を自動配置。
     - Gaussian の場合: **`gaussian_input_generator_pro`**。
     - PySCF の場合: **`pyscf_calculator`** を使えば MoleditPy 内で直接量子化学計算を実行可能。
  4. **クラスタへの投入**: **`job_manager`** でリモートスパコン (SLURM/PBS/SGE 等) へ SSH 経由でジョブ投入。
  5. **計算結果の解析**:
     - 振動数・IR スペクトル: **`orca_freq_analyzer`** または **`gaussian_freq_analyzer`**（基準振動の 3D アニメーションおよび GIF 出力対応）。
     - 分子軌道 (HOMO/LUMO): **`gaussian_mo_analyzer`** または **`orca_result_analyzer`**。
     - 芳香属性: **`orca_nics_analyzer`** で 2D 遮蔽等高線マップおよび 3D ICSS 等値面を表示。

---

### ユースケース 2: 表面科学・結晶スラブモデル・周期的 DFT（VASP / Quantum ESPRESSO / CP2K）
**シナリオ**: 触媒や結晶の CIF ファイルから特定の結晶面を切り出し、真空層を付加してスラブモデルを作成し、周期的 DFT 入力を生成したい。

* **推奨ツールチェーン**:
  1. **結晶構造の確認**: **`cif_viewer`** で `.cif` ファイルを読み込み、単位格子およびスーパーセル ($2\times2\times2$ 等) を可視化。
  2. **スラブの切り出し**: **`slab_builder`** でミラー指数 $(hkl)$ を指定してスラブを切り出し、層数や真空層の厚み、終端原子を設定。
  3. **周期的 DFT 入力生成**:
     - VASP: **`vasp_input_generator`**（POSCAR, INCAR, KPOINTS, 推奨 PAW POTCAR）。
     - Quantum ESPRESSO: **`qe_input_generator`**（`pw.x` 入力ファイル）。
     - CP2K: **`cp2k_input_generator`**（Quickstep 入力、GTH/MOLOPT 擬ポテンシャル設定）。
  4. **ジョブ投入**: **`job_manager`** を通じて計算サーバーへ投入。

---

### ユースケース 3: 配座探索・絡まった柔軟鎖やアルキル鎖の整形
**シナリオ**: 長いアルキル鎖や柔軟な環構造が立体障害を起こして絡まり、不自然な配座になっている。

* **推奨ツールチェーン**:
  1. **立体衝突の解消**: **`complex_molecule_untangler`**（モンテカルロ衝突解消）を実行し、重なり合った環や側鎖を自動でほどく。
  2. **アルキル鎖の直線化**: **`all-trans_optimizer`** を適用し、折れ曲がった脂肪族炭素鎖を一発で理想的な all-trans（アンチペリプラナー, $180^\circ$）ジグザグ配座に整形。
  3. **配座探索**: **`conformational_search`** で低エネルギー配座群をサンプリング。
  4. **座標・結合の微調整**: **`bond_editor`** や **`xyz_editor`** で特定の結合長や結合角を精密に設定。

---

### ユースケース 4: 論文用高解像度図・表紙アート・3D アニメーション作成
**シナリオ**: 論文、スライド、TOC グラフィック用に、高品質なレイトレーシング図やスタイル加工された 3D 図、分子回転 GIF を作成したい。

* **推奨ツールチェーン**:
  1. **アプリ内高解像度キャプチャ**: **`advanced_rendering`**（SSAO、輪郭線、PBR マテリアル）を有効化し、**`high_res_imager`** で背景透過の 4K/8K 画像を出力。
  2. **視点の精密固定**: **`camera_position_setter`** で主要座標軸（$+X, -X, +Z$ 等）に揃えるか、視点をブックマーク保存。
  3. **Blender / POV-Ray 連携**:
     - 高品位レンダリング: **`blender_export`** で Blender 用 Python スクリプト (`bpy`) を生成。
     - 表紙・アート風レンダリング: **`blender_export_pro`** でカートゥーン、ガラス、クレイ、ローポリなどのスタイルを選択して出力。
     - POV-Ray: **`povray_export`** で `.pov` シーンファイルを出力。
  4. **アニメーション・GIF**:
     - 分子の回転展示: **`rotation_giffer`** または **`auto_rotator`**。
     - 分子動力学 (MD) トラジェクトリ再生: **`animated_xyz_giffer`**。

---

### ユースケース 5: AI 分子アシスタント・自動化
**シナリオ**: 分子の性質や合成経路について LLM に相談したい、あるいは外部のデスクトップ AI アシスタントから MoleditPy を操作したい。

* **推奨ツールチェーン**:
  1. **対話型 AI チャット**:
     - Google Gemini: **`chat_with_molecule_neo`**（描画中分子の SMILES・物性を自動注入）。
     - OpenAI ChatGPT: **`chat_with_molecule_neo_chatgpt`**。
     - 完全ローカル・オフライン LLM (Ollama, LM Studio 等): **`chat_with_molecule_neo_local`**。
  2. **デスクトップ AI 連携**: **`mcp_server`** を起動し、Claude Desktop などのエージェントツールから Model Context Protocol 経由で MoleditPy の構造を読み書き。

---

### ユースケース 6: 有機合成ルート検討・保護基導入・スペクトル予測
**シナリオ**: 試薬名から構造を呼び出し、保護基を一発で付け替え、反応式をまとめ、マススペクトルや NMR を予測したい。

* **推奨ツールチェーン**:
  1. **構造の呼び出し**:
     - 慣用名/CAS番号から: **`pubchem_name_ressolver`**、またはオフライン IUPAC 変換の **`opsin_name_to_structure`**。
     - 文献の画像から: **`decimer_plugin`**（AI 画像構造認識）。
     - ChemDraw から: **`paste_from_chemdraw`** でクリップボードから直接貼り付け。
  2. **保護基・官能基の導入**: **`group_template`** パレットから Boc, Ts, TBS, Fmoc など 310 種以上の略号をワンクリックで結合に配置。
  3. **反応式の描画**: **`reaction_sketcher`** で矢印・条件テキストを配置して反応スキームを作成。
  4. **物性・スペクトル予測**:
     - NMR シフト予測: **`nmr_predictor_nmrshiftdb2`** ($^1\text{H}$ / $^{13}\text{C}$)。
     - マススペクトル予測: **`ms_spectrum_simulation_neo`** および **`compound_info_report`**（付加イオン $[M+H]^+$, $[M+Na]^+$ 等の精密質量リスト）。

---

## 第2部：全 78 プラグイン対応 課題・解決策一覧表

### 1. インポート・ファイル形式変換
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| 多様な化学ファイル (PDB, InChI, CML 等) をインポートしたい | **OpenBabel Conversion Tool** | `openbabel_conversion_tool` | `openbabel-wheel` |
| クリップボードの XYZ 座標テキストをファイル保存なしで即貼り付けたい | **Paste XYZ** | `paste_xyz` | 標準機能 |
| ChemDraw で描いた構造をクリップボードから直接貼り付けたい | **Paste from ChemDraw** | `paste_from_chemdraw` | ChemDraw 25.5 検証済 |
| 文献やスライドの画像・スクリーンショットから構造を復元したい | **DECIMER Image Importer** | `decimer_plugin` | `DECIMER`, `Pillow` |
| CIF ファイルから結晶構造や単位格子を可視化したい | **CIF Viewer** | `cif_viewer` | `pymatgen` |
| 組織内・イントラネットの化学構造データベースと連携したい | **Molibrary Browser** | `molibrary` | Molibrary サーバー |
| 機密分子プロジェクトをパスワード付きで安全に保存したい | **Encrypted Project** | `encrypted_project` | `cryptography` (AES-128) |
| Gaussian の `.cube` ファイル（電子密度・分子軌道）を可視化したい | **Cube File Viewer** | `cube_file_viewer` | `pyvista`, `numpy` |
| Cube ファイルを PBR マテリアルやアンビエントオクルージョンで美麗に表示したい | **Cube File Viewer Advanced** | `cube_file_viewer_advanced` | `pyvista`, `numpy` |
| Gaussian FCHK ファイルを自動判別して適切な解析ツールへ渡したい | **Gaussian FCHK Loader** | `gaussian_fchk_loader` | 振動解析 / 軌道解析へ自動振分 |

---

### 2. 化合物名・同定・データベース
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| 慣用名（カフェインなど）や CAS 番号から構造を検索・呼び出したい | **PubChem Name Resolver** | `pubchem_name_ressolver` | PubChem REST API |
| 描いた分子の正確な分子量・化学式・IUPAC 名を PubChem で調べたい | **PubChem Structure Identifier** | `pubchem_structure_identifier` | PubChem 照会 |
| 完全オフライン環境で系統的 IUPAC 名から構造へ変換したい | **OPSIN Name to Structure** | `opsin_name_to_structure` | Java JRE, `py2opsin` |
| 精密質量・付加イオン種 ($[M+H]^+$, $[M+Na]^+$ 等) の合成レポートを作りたい | **Compound Info Report** | `compound_info_report` | 実験ノート・報告書作成 |

---

### 3. 2D 描画・置換基・反応式
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| よく使う保護基や置換基（Boc, Ts, TBS, Ph 等）を一発配置したい | **Group Template** | `group_template` | 310種以上の置換基パレット |
| 矢印や試薬条件を含む 2D 化学反応スキームを描きたい | **Reaction Sketcher** | `reaction_sketcher` | 反応式専用ツールバー |
| R基や配位結合位置の目印としてダミー原子 (`*`) を配置したい | **Dummy Atom Mode** | `dummy_atom_mode` | 2D キャンバスへ `*` を追加 |
| 3D 座標を壊さずに 2D 上での一部構造変更だけを反映させたい | **Structural Updater** | `structural_updater` | 差分アップデート |
| 2D スケッチ上に立体的な遠近感やウェッジ・ダッシュ陰影を反映したい | **3D Molecule on 2D** | `3d_molecule_on_2d` | 3D 姿勢連動プロジェクション |

---

### 4. 3D 配座・立体構造最適化
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| 高精度な半経験的量子化学計算法 (GFN2-xTB) で高速最適化したい | **xTB Optimizer** | `xtb_optimizer` | `tblite`, `ase` |
| 全周期表 ($Z=1..118$) に対応するユニバーサル力場で最適化したい | **PMEFF Plugin** | `pmeff_plugin` | 外部バイナリ不要の独自力場 |
| 非経験的 Hartree-Fock や DFT でアプリ内直接構造最適化を行いたい | **PySCF Calculator** | `pyscf_calculator` | `pyscf`, `geometric` |
| 複雑に重なり合ったり絡まった立体構造の立体衝突を解消したい | **Complex Molecule Untangler** | `complex_molecule_untangler` | モンテカルロ法 |
| 柔軟な分子の低エネルギー配座群を自動探索したい | **Conformational Search** | `conformational_search` | 配座サンプリング・フィルタ |
| 折れ曲がったアルキル鎖を一発で真っ直ぐなジグザグ配座に揃えたい | **All-Trans Optimizer** | `all-trans_optimizer` | 二面角を一括 $180^\circ$ 調整 |
| 力場による構造緩和アニメーションをリアルタイムに段階確認したい | **Step Optimizer** | `step_optimizer` | ステップ毎の 3D 緩和表示 |

---

### 5. 3D 座標編集・ゴースト原子
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| 原子座標 $(x, y, z)$ や元素記号を表計算形式で直接編集したい | **XYZ Editor** | `xyz_editor` | ゴースト原子追加対応 |
| 3D 上で結合長をミリ単位で指定したり、クリックで結合を作成/切断したい | **Bond Editor** | `bond_editor` | 3D 上での対話的結合操作 |
| 個々の原子の形式電荷やラジカル数を指定し、全電荷・スピンを確認したい | **Charge Editor** | `charge_editor` | DFT 計算前チェック |
| 3D 空間で特定の原子を選択した官能基へ置換したい（周囲の座標は維持） | **3D Functional Group Replacer** | `functional_group_replacer_3d` | 3D 官能基置換 |
| 芳香環中心を自動検出し、NICS(0)/NICS(1) のゴーストプローブを打ちたい | **NICS Placer** | `nics_placer` | Bq 原子自動配置 |
| 結晶面を指定してスラブモデルを切り出し、真空層を設けたい | **Slab Builder** | `slab_builder` | ミラー指数 $(hkl)$ スラブ作成 |

---

### 6. DFT・量子化学計算 入力ファイル作成
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| ORCA の高機能な入力ファイルをキーワード検証付きで作成したい | **ORCA Input Generator Pro** | `orca_input_generator_pro` | ORCA 詳細設定ダイアログ |
| 現在の XYZ 座標からシンプルな ORCA 入力を素早く生成したい | **ORCA xyz2inp GUI** | `orca_xyz2inp_gui` | 簡易テンプレート |
| Gaussian 用入力 (`.gjf` / `.com`) を各種プリセットから作成したい | **Gaussian Input Generator Pro** | `gaussian_input_generator_pro` | ルートセクション構文チェック |
| PySCF 実行用 Python スクリプトを生成したい | **PySCF Input Generator** | `pyscf_input_generator` | 基底関数・計算条件設定 |
| GAMESS (US) 用の入力デッキを作成したい | **GAMESS Input Generator** | `gamess_input_generator` | `$CONTRL`, `$BASIS` 等 |
| MOPAC 半経験的計算用入力を作成したい | **MOPAC Input Generator** | `mopac_input_generator` | PM6, PM7, RM1 対応 |
| Psi4 用の入力スクリプトを作成したい | **Psi4 Input Generator** | `psi4_input_generator` | Psi4 入力生成 |
| NWChem 用の入力ファイルを作成したい | **NWChem Input Generator** | `nwchem_input_generator` | メモリ・理論指定 |
| VASP 入力一式 (POSCAR, INCAR, KPOINTS) を作成したい | **VASP Input Generator** | `vasp_input_generator` | 真空セルまたは結晶から生成 |
| Quantum ESPRESSO pw.x 用入力ファイルを作成したい | **Quantum ESPRESSO Input Generator** | `qe_input_generator` | スーパーセル・k点メッシュ |
| CP2K Quickstep 用入力ファイルを作成したい | **CP2K Input Generator** | `cp2k_input_generator` | GTH/MOLOPT 擬ポテンシャル |
| 結合環境を判別して環歪みエネルギー算出用のホモデスモティック反応式を作りたい | **Strain Homodesmotic Reaction Generator** | `strain_homodesmotic_reaction_generator` | 反応量論バランス自動構築 |

---

### 7. 計算結果解析・可視化
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| Gaussian の振動数を解析し、IR スペクトル表示と基準振動アニメ GIF を出力したい | **Gaussian Freq Analyzer** | `gaussian_freq_analyzer` | FCHK 振動数解析 |
| ORCA の出力から振動数・赤外吸収スペクトルを解析したい | **ORCA Freq Analyzer** | `orca_freq_analyzer` | ORCA 出力解析 |
| Gaussian FCHK ファイルから分子軌道 (HOMO/LUMO 等) を Cube 生成して描画したい | **Gaussian MO Analyzer** | `gaussian_mo_analyzer` | S, P, D, F, G 殻対応 |
| ORCA 出力からエネルギー収束、軌道順位、TD-DFT 吸収スペクトルを総合解析したい | **ORCA Result Analyzer** | `orca_result_analyzer` | 総合ポストプロセッサ |
| ORCA 出力から 2D NICS 遮蔽等高線マップや 3D ICSS 等値面を描きたい | **ORCA NICS Analyzer** | `orca_nics_analyzer` | 芳香属性 3D 評価 |
| 静電ポテンシャル (ESP) を電子密度等値面上にカラーマッピングしたい | **Mapped Cube Viewer** | `mapped_cube_viewer` | 2つの Cube ファイルから描画 |
| 最大4つの Cube ファイル（軌道・密度等）を 3D 空間で並列・重ね合わせ比較したい | **Orbital Comparator** | `orbital_comparator` | 複数軌道の同時比較 |
| $^1\text{H}$ および $^{13}\text{C}$ の NMR 化学シフトを予測したい | **NMR Predictor (nmrshiftdb2)** | `nmr_predictor_nmrshiftdb2` | Java JRE |
| 電子イオン化マススペクトル (EI-MS) の開裂パターンをシミュレーションしたい | **MS Spectrum Simulation Neo** | `ms_spectrum_simulation_neo` | 同位体比・ピーク拡がり対応 |
| 分子の点群対称性 (Schoenflies 記号) を判定し、対称化座標を得たい | **Symmetry Analyzer** | `symmetry_analyzer` | `pymatgen` |
| 複数の 3D 配座を重ね合わせて RMSD を計算したい | **Molecule Comparator** | `molecule_comparator` | 3D 重ね合わせ整列 |

---

### 8. スパコン・HPC ジョブ管理
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| リモートクラスタへ SSH 経由でジョブ投入し、キュー監視や結果回収を行いたい | **Job Manager** | `job_manager` | SLURM, PBS, SGE, LSF, ローカル実行 |

---

### 9. レンダリング・スタイル・レイトレーシング (Blender / POV-Ray)
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| PBR シェーディング、陰影 (SSAO)、輪郭線、被写界深度を設定したい | **Advanced Rendering** | `advanced_rendering` | `pyvista` 高品位レンダリング |
| MoleditPy 全体をダークモードテーマに切り替えたい | **Dark Mode Theme** | `dark_mode_theme` | アプリ内テーマ切替 |
| プレゼン用に特定の原子だけを任意の色でハイライトしたい | **Atom Colorizer** | `atom_colorizer` | 原子カラーリング |
| 特定の結合をハイライトしたい | **Bond Colorizer** | `bond_colorizer` | 結合カラーリング |
| 分子の周りに半透明のファンデルワールス表面を重ねて表示したい | **VDW Radii Overlay** | `vdw_radii_overlay` | VDW 球オーバーレイ |
| 双極子モーメントなどの物理ベクトルを矢印で 3D 表示したい | **Vector Viewer** | `vector_viewer` | ベクトル描画 |
| カメラを主軸 ($+X, -X, +Z$ 等) に正確に揃えたり、視点を保存したい | **Camera Position Setter** | `camera_position_setter` | 視点位置プリセット管理 |
| デモ画面用に分子を 3D ビューで自動回転させ続けたい | **Auto Rotator** | `auto_rotator` | ターンテーブル回転 |
| 背景透過の超高解像度 (4K/8K) 論文用 PNG 画像を出力したい | **High Resolution Imager** | `high_res_imager` | 高解像度スクショ |
| 複数フレームの XYZ (MD トラジェクトリ) からアニメーション GIF を作成したい | **Animated XYZ Giffer** | `animated_xyz_giffer` | `Pillow` |
| 分子が 360 度回転するシームレスなループ GIF を作成したい | **Rotation Giffer** | `rotation_giffer` | `Pillow` |
| Blender で分子の 3D メッシュを自動生成するスクリプトを出力したい | **Blender Export** | `blender_export` | `bpy` スクリプト生成 |
| Blender 用にカートゥーン、ガラス、粘土、ローポリ等のスタイルで出力したい | **Blender Export Pro** | `blender_export_pro` | スタイル別プレビュー付き |
| POV-Ray 用のシーンファイルを出力して本格レイトレーシングを行いたい | **POV-Ray Export** | `povray_export` | `.pov` ファイル生成 |

---

### 10. AI 分子アシスタント・連携 (Gemini / ChatGPT / Local / MCP)
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| Google Gemini に分子の性質や合成について質問したい（構造自動送信） | **Chat with Molecule Neo (Gemini)** | `chat_with_molecule_neo` | `google-genai` |
| OpenAI ChatGPT に分子について質問したい（構造自動送信） | **Chat with Molecule Neo (ChatGPT)** | `chat_with_molecule_neo_chatgpt` | `openai` |
| オフライン・完全非公開のローカル LLM (Ollama 等) と対話したい | **Chat with Molecule Neo (Local)** | `chat_with_molecule_neo_local` | OpenAI 互換ローカル API |
| Claude Desktop や外部 AI エージェントから MoleditPy を操作したい | **MCP Server** | `mcp_server` | Model Context Protocol サーバー |

---

### 11. アプリケーションユーティリティ・設定・スクリプト
| やりたいこと | おすすめプラグイン | プラグイン ID | 必要な依存・備考 |
| :--- | :--- | :--- | :--- |
| 公式レジストリからプラグインを検索・ワンクリック追加・更新したい | **Plugin Installer** | `plugin_installer` | アプリ内プラグインストア |
| 配色や表示設定のプリセットを保存・切り替えたい | **Settings Saver** | `settings_saver` | 設定プリセット管理 |
| プロジェクトファイル (`.pmeprj`) に作成日時や変更履歴メタデータを記録したい | **Metadata Saver** | `metadata_saver` | デバッグ・追跡記録用 |
| アプリ実行中の Python REPL を起動して内部変数 (`mw`, `mol`) を操作したい | **Python Console** | `console` | インタラクティブ Python 実行環境 |

---

## プラグインのインストールと管理

- **プラグインマネージャー**: MoleditPy のメニュー **プラグイン** $\rightarrow$ **プラグインマネージャー** から、インストール済みのプラグインの有効/無効化や検索が可能です。
- **プラグインインストーラー**: 未インストールのプラグインは、**Plugin Installer** (`plugin_installer`) を利用してワンクリックで公式レジストリから導入できます。
- 詳細な管理方法については [プラグインの使い方](./Using-Plugins-JP) をご覧ください。
