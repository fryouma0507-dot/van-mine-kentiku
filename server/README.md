## vanmine サーバー用MOD構成

総RAM 8GB・同時接続約10人を想定した構成です。

このディレクトリの `mods/` にある81個のJARが、サーバー用の配布内容です。

旧 `server` ブランチの `12b59b9` から移設した構成を基に、Biomes O’ PlentyをTerralithへ差し替えています。旧構成専用のTerraBlenderとGlitchCoreも除去し、今回、料理・地形・構造物の本体9件と前提3件を追加し、その後Incendium Legacy・Nullscapeの2件を追加し、一括破壊MODをVeinMiner系からLiteminer（＋Amber・Konfig）へ差し替えた結果、JAR数は81個です。

### 導入手順

1. Java 25とMinecraft Java Edition 26.3用のNeoForge 26.3.0.119を用意します。
2. サーバーを停止し、ワールドと既存の設定・MODをバックアップします。
3. 専用のサーバーディレクトリの `mods/` に、この `mods/` の全JARを配置します。旧版の同名MODを重複させないでください。
4. 同梱の `config/clifftree.json` をサーバーの `config/clifftree.json` へコピーします。Sky Biomesを無効化する設定です。既存の同名設定がある場合は内容を確認して統合してください。
5. 起動時は総RAM 8GBの環境で最大ヒープ `-Xmx6G` を目安にし、サーバーの `run.sh` または `run.bat` から起動します。

### 構成上の注意

- Incendium Legacy・Nullscapeをサーバーのみへ追加しました。追加の前提・参加者側MODは不要です。[追加記録と既存ディメンションの注意](../../../doc/materials/implementation/mod-additions-nether-end-2026-12-06.hm.md)を確認してください。Incendiumはアルファ版で、導入後の起動・生成は未確認です。

- 今回の追加は本体9件・前提3件です。追加一覧と未確認事項は[今回の追加記録](../../../doc/materials/implementation/mod-additions-2026-12-06.hm.md)を参照してください。
- `config/clifftree.json` はSky Biomesと代替パノラマを無効化します。地上バイオームの空色・雲色などの変更は残り、空の演出すべてを無効化した設定ではありません。
- qraftyfiedは26.3通常版を配置しています。Terralith専用版は未確認です。Geophilic・CliffTree・Terralithの生成定義の共存も未検証です。
- Tectonic・CliffTreeの必須Apollib、Formations Overworldの必須Formations、Croptopiaの必須EpheroLibを追加しています。

- Athenaは描画用ですが、この版のCobbleFurniesが両側の必須依存先として指定しているため残しています。
- JEIはサーバー側のレシピ同期にも使うため、MezzConfigとともに残しています。
- クライアント専用のSeasonHud・Fusionは同梱していません。
- Terralith 2.6.5はサーバー側に導入しています。必須のLithostitched 1.8.0以上に対し、2.0.6を同梱しています。
- Terralithは新規ワールドへの導入を推奨します。既存ワールドへの追加や導入後の取り外しは避けてください。Biomes O’ Plentyのブロックを使用した既存ワールドも、そのまま移行できるとは限りません。[Terralith公式の注意事項](https://modrinth.com/mod/terralith)
- Biomes O’ Plentyと専用ライブラリのTerraBlender・GlitchCoreは、両側の配布から除去しています。
- 参加者用クライアントにはTerralithを同梱していません。Terralithによるサーバーの地形生成に、クライアント側への追加は不要です。
- 過去の起動確認はBiomes O’ Plentyを含む旧構成に対するものです。Terralith差し替え後のサーバー起動・ワールド生成・接続は、今回の変更では確認していません。

### 対応バージョン

| 項目 | バージョン |
|---|---|
| Minecraft | Java Edition 26.3 |
| MODローダー | [NeoForge 26.3.0.119](https://maven.neoforged.net/releases/net/neoforged/neoforge/26.3.0.119/) |
| Java | 25 |

導入先の「両方」はサーバーとクライアントの双方、「サーバー」「クライアント」はそれぞれの導入先を示します。下表には、この配布に実際に含むMODだけを掲載しています。

### 本体 Mod 一覧

#### 今回追加したネザー・エンド改変

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| Incendium Legacy | ネザーの地形・バイオーム・構造物・攻略要素を改変 | ネザー・エンド | サーバー | `5.5.4+26.3`（alpha） | [Modrinth](https://modrinth.com/mod/incendium/version/D4vWUd23) | `Incendium_26.3_v5.5.4+26.3.jar` |
| Nullscape | エンドの島の形状・高度差・バイオームを改変 | ネザー・エンド | サーバー | `2.0.1+26.3` | [Modrinth](https://modrinth.com/mod/nullscape/version/79OyFQtd) | `Nullscape_26.3_v2.0.1+26.3.jar` |


#### 今回追加した料理・地形・構造物

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| Farmer’s Delight 26 Neo Ver | 農業・調理の拡張（非公式移植） | 料理・農業 | 両方 | `1.3.3-fix10` | [配布元](https://www.curseforge.com/minecraft/mc-mods/farmers-delight-26-neo-ver/files/9840462) | `FarmersDelight-26.3-1.3.3-fix10.jar` |
| Geophilic | 倒木・低木・岩など植生と小景観の改変 | 地形・植生 | サーバー | `3.7` | [配布元](https://modrinth.com/mod/geophilic/version/5kFV8CEz) | `Geophilic v3.7.mod.jar` |
| Immersive Structures | 地域に合った建物の追加 | 構造物 | サーバー | `2.4.0` | [配布元](https://modrinth.com/mod/immersive-structures/version/meT7k7Eq) | `[neoforge]imst-26.3-2.4.0.jar` |
| CliffTree | 自然なバイオーム・海岸・河床・洞窟の改変 | 地形・植生 | サーバー | `4.0.3` | [配布元](https://modrinth.com/mod/clifftree/version/upXJw45f) | `clifftree-4.0.3-neoforge-26.3.jar` |
| Croptopia | 作物・果樹・料理の追加 | 料理・農業 | 両方 | `4.3.3` | [配布元](https://www.curseforge.com/minecraft/mc-mods/croptopia/files/9636330) | `croptopia-neoforge-26.3-4.3.3.jar` |
| Formations Overworld | 小屋・遺構・荷車などの追加 | 構造物 | サーバー | `1.0.5+c` | [配布元](https://modrinth.com/mod/formations-overworld/version/jRPqlunS) | `formationsoverworld-1.0.5c-mc1.21+.jar` |
| qraftyfied: STRUCTURES | 農場・風車・遺跡などの追加 | 構造物 | サーバー | `13.0.0-26.3` | [配布元](https://modrinth.com/mod/qraftyfied/version/cpRes8NL) | `qraftyfied-13.0.0-26.3.jar` |
| Tectonic | 山脈・大陸・海の地形改変 | 地形・植生 | サーバー | `3.0.32` | [配布元](https://modrinth.com/mod/tectonic/version/tzhzB8SC) | `tectonic-3.0.32-neoforge-26.3.jar` |
| [W] WildCamps | 放棄された野営地の追加 | 構造物 | サーバー | `1.0.1` | [配布元](https://modrinth.com/mod/w-wildcamps/version/rGGdLW52) | `wildcamps-(neoforge)-1.0.1-(26.3).jar` |


#### バイオーム・四季・冒険インフラ

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| Terralith | バニラのブロックで約100のバイオームと多彩な地形を追加 | バイオーム・地形改変 | サーバー | `2.6.5+26.3` | [Modrinth](https://modrinth.com/mod/terralith/version/GpiePbRq) | `Terralith_v2.6.5+26.3-neoforge.jar` |
| Ecliptic Seasons | 二十四節気ベースの四季（天候・日照・積雪・作物変化）を追加 | 四季 | 両方 | `0.15.6` | [Modrinth](https://modrinth.com/mod/ecliptic-seasons/version/i7LAJqYh) | `EclipticSeasons-26.3-neoforge-0.15.6.jar` |
| Sophisticated Backpacks | アップグレード可能な高機能バックパックを追加 | バックパック | 両方 | `26.3-3.26.23.2266` | [Modrinth](https://modrinth.com/mod/sophisticated-backpacks/version/876hPUgq) | `sophisticatedbackpacks-26.3-3.26.23.2266.jar` |
| Liteminer | キー長押し＋ホイール切替で鉱石・原木・一般ブロックや各種形状を一括破壊（要 Amber・Konfig） | 一括破壊 | 両方 | `4.5.2+26.3` | [Modrinth](https://modrinth.com/mod/liteminer/version/P7DfaurH) | `liteminer-neoforge-4.5.2+26.3.jar` |
| GraveStone Mod | 死亡地点に墓を生成し持ち物を保護 | お墓 | 両方 | `neoforge-1.0.41+26.3` | [Modrinth](https://modrinth.com/mod/gravestone-mod/version/9Ns9qBAE) | `gravestone-neoforge-1.0.41+26.3.jar` |
| Waystones | 拠点間ワープができる道標・スクロールを追加 | テレポート石 | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/waystones/version/CEfraVFf) | `waystones-neoforge-26.3-26.3.0.3.jar` |

#### 建築・装飾・建築補助

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| Macaw’s Furniture | 机・椅子・棚などの家具を追加 | 建築（家具） | 両方 | `3.4.2` | [Modrinth](https://modrinth.com/mod/macaws-furniture/version/uozKZar1) | `mcw-furniture-3.4.2-mc26.3neoforge.jar` |
| Macaw’s Bridges | 木製・石製など各種の橋を追加 | 建築（外装） | 両方 | `3.1.2` | [Modrinth](https://modrinth.com/mod/macaws-bridges/version/XYmXzoYz) | `mcw-bridges-3.1.2-mc26.3neoforge.jar` |
| Macaw’s Fences and Walls | 門・柵・壁のバリエーションを追加 | 建築（外装） | 両方 | `1.2.1` | [Modrinth](https://modrinth.com/mod/macaws-fences-and-walls/version/FqeBH5BQ) | `mcw-fences-1.2.1-mc26.3neoforge.jar` |
| Macaw’s Roofs | 屋根材を追加 | 建築（外装） | 両方 | `2.3.2` | [Modrinth](https://modrinth.com/mod/macaws-roofs/version/BvcpY8hI) | `mcw-roofs-2.3.3-mc26.3neoforge.jar` |
| Macaw’s Doors | ドアの種類を追加 | 建築（外装） | 両方 | `1.1.5` | [Modrinth](https://modrinth.com/mod/macaws-doors/version/E2VcPSnN) | `mcw-doors-1.1.5-mc26.3neoforge.jar` |
| Macaw’s Windows | 窓・ブラインド・カーテンを追加 | 建築（外装） | 両方 | `2.4.3` | [Modrinth](https://modrinth.com/mod/macaws-windows/version/bR0T8isX) | `mcw-windows-2.4.3-mc26.3neoforge.jar` |
| Macaw’s Stairs | 階段のバリエーションを追加 | 建築（外装） | 両方 | `1.0.2` | [Modrinth](https://modrinth.com/mod/macaws-stairs/version/SxwPujmc) | `mcw-stairs-1.0.2-mc26.3neoforge.jar` |
| Macaw’s Lights and Lamps | 街灯・ランプ・照明器具を追加 | 建築（照明） | 両方 | `1.1.5` | [Modrinth](https://modrinth.com/mod/macaws-lights-and-lamps/version/qpLnrKeQ) | `mcw-lights-1.1.5-mc26.3neoforge.jar` |
| Macaw’s Paths and Pavings | 小道・舗装ブロックを追加 | 建築（外装） | 両方 | `1.1.1` | [Modrinth](https://modrinth.com/mod/macaws-paths-and-pavings/version/hQ1wZDL5) | `mcw-paths-1.1.1-mc26.3neoforge.jar` |
| CobbleFurnies | 部屋ごとの生活感のある家具を追加 | 建築（家具） | 両方 | `1.2.1-26.3` | [Modrinth](https://modrinth.com/mod/cobblefurnies/version/yov2fVOd) | `CobbleFurnies-NeoForge-26.3-1.2.1.jar` |
| Fantasy’s Furniture | 中世・ファンタジー家具の本体（下記モジュール必須） | 建築（家具） | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/fantasy-furniture/version/fZnGGK9p) | `fantasyfurniture-26.3.4.jar` |
| Fantasy’s Furniture - Decorations | Fantasy’s Furniture 追加装飾モジュール | 建築（家具） | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-decorations/version/IUyeevfT) | `fantasyfurniture_decorations-26.3.4.jar` |
| Fantasy’s Furniture - Nordic | 北欧風家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-nordic/version/TjXMfXVV) | `fantasyfurniture_nordic-26.3.3.jar` |
| Fantasy’s Furniture - Venthyr | ゴシック調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-venthyr/version/DBwRQrJm) | `fantasyfurniture_venthyr-26.3.3.jar` |
| Fantasy’s Furniture - Dunmer | ダークエルフ調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-dunmer/version/jyHPSLZ1) | `fantasyfurniture_dunmer-26.3.3.jar` |
| Fantasy’s Furniture - Bone | 骨系家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-bone/version/L43e5rsa) | `fantasyfurniture_bone-26.3.3.jar` |
| Fantasy’s Furniture - Royal | 王室調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-royal/version/YORw9Nwf) | `fantasyfurniture_royal-26.3.3.jar` |
| Fantasy’s Furniture - Necrolord | ネクロ調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-necrolord/version/MuSYteTD) | `fantasyfurniture_necrolord-26.3.3.jar` |
| Rechiseled | 600 種以上の装飾ブロックと接続テクスチャを追加 | 建築（建材） | 両方 | `1.2.6a-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/rechiseled/version/63RbtVZs) | `rechiseled-1.2.6a-neoforge-mc26.3.jar` |
| Stoneworks | バニラ石材系の建築ブロックバリエーションを追加 | 建築（建材） | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/stoneworks/version/5olPmMQu) | `stoneworks-v26.3.4-mc26.3.x+neoforge.jar` |
| Diagonal Fences | フェンスの斜め接続に対応 | 建築（細部） | 両方 | `26.3.0` | [Modrinth](https://modrinth.com/mod/diagonal-fences/version/W0cmNrxC) | `diagonalfences-v26.3.0-mc26.3.x+neoforge.jar` |
| Dawn of Time | 和風・西洋など文化様式別の建材 400 種以上を追加 | 建築（建材） | 両方 | `1.11.0` | [Modrinth](https://modrinth.com/mod/dawn-of-time/version/Kof3PABy) | `dawnoftimebuilder-neoforge-26.3-1.11.0.jar` |
| Building Wands | 範囲設置・延長・コピペができる建築補助の杖を追加 | 建築補助 | 両方 | `3.3.2_release_neoforge_26.3` | [Modrinth](https://modrinth.com/mod/building-wands/version/LueLVy7e) | `BuildingWands_3.3.2_release_neoforge_26.3.jar` |
| Effortless Building | 対称ミラー・壁/床/円/球の一括配置・Undo/Redo | 建築補助 | 両方 | `4.3` | [Modrinth](https://modrinth.com/mod/effortless-building/version/JblZjSyo) | `effortlessbuilding-neoforge-26.3-4.3.jar` |
| Camera Mod | ゲーム内で写真を撮影し額縁やアルバムに飾れる | 演出・建築 | 両方 | `neoforge-1.1.10+26.3` | [Modrinth](https://modrinth.com/mod/camera-mod/version/Mgwc125T) | `camera-neoforge-1.1.10+26.3.jar` |

#### 自然生成の建造物

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| Explorify | バニラ調の小〜中規模建造物を追加 | 建造物 | サーバー | `v1.6.6` | [Modrinth](https://modrinth.com/mod/explorify/version/oyrAnNG8) | `Explorify v1.6.6.mod.jar` |
| Towns and Towers | 新しい村・前哨基地・海上の船などを追加 | 建造物（村） | サーバー | `1.13.13` | [Modrinth](https://modrinth.com/mod/towns-and-towers/version/vHZIKy6e) | `t_and_t-fabric-neoforge-1.13.13.jar` |
| ChoiceTheorem’s Overhauled Village | バイオームに適応した大規模な村・前哨基地を追加 | 建造物（村） | サーバー | `4.2.2b` | [Modrinth](https://modrinth.com/mod/ct-overhaul-village/version/lJkQTrca) | `[neoforge]ctov-26-3-4.2.2b-dev-shadow.jar` |
| MVS - Moog’s Voyager Structures | 130 種以上のバニラ調構造物を追加 | 建造物 | サーバー | `5.1.3` | [Modrinth](https://modrinth.com/mod/moogs-voyager-structures/version/PiFoSPXI) | `MoogsVoyagerStructures-universal-1.21-5.1.3.jar` |
| Sparse Structures | 多数の構造物 Mod 併用時の生成間隔を調整 | 建造物（最適化） | サーバー | `3.1.5` | [Modrinth](https://modrinth.com/mod/sparsestructures/version/ldvQuWyy) | `sparsestructures-neoforge-26.3-3.1.5.jar` |
| Structure Layout Optimizer | Jigsaw 構造物の生成処理を高速化 | 建造物（最適化） | サーバー | `1.1.5+26.3-neoforge` | [Modrinth](https://modrinth.com/mod/structure-layout-optimizer/version/R4Ik6KlW) | `structure_layout_optimizer-1.1.5+26.3-neoforge.jar` |

#### 軽量化・運用・収納・QoL

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| FerriteCore | メモリ使用量を削減 | 軽量化 | 両方 | `9.0.0-neoforge` | [Modrinth](https://modrinth.com/mod/ferrite-core/version/LtVvw4uS) | `ferritecore-9.0.0-neoforge.jar` |
| Clumps | 経験値オーブを統合してエンティティ負荷を軽減 | 軽量化 | 両方 | `26.3.2` | [Modrinth](https://modrinth.com/mod/clumps/version/kV095inH) | `Clumps-neoforge-26.3-26.3.2.jar` |
| Alternate Current | レッドストーン回路の計算を最適化 | 軽量化 | サーバー | `neoforge-mc26.3-1.9.0` | [Modrinth](https://modrinth.com/mod/alternate-current/version/wmoZzY3I) | `alternate_current-mc26.3-1.9.0.jar` |
| Packet Fixer | ネットワークパケットサイズ超過エラーを回避 | 通信安定 | 両方 | `3.3.7` | [Modrinth](https://modrinth.com/mod/packet-fixer/version/Fq2YuqLr) | `PacketFixer-neoforge-3.3.7.jar` |
| Chunky | チャンクの事前生成による探索ラグ軽減 | 運用 | サーバー | `1.5.66` | [Modrinth](https://modrinth.com/mod/chunky/version/sDFaDSkE) | `Chunky-NeoForge-1.5.66.jar` |
| spark | TPS・メモリ負荷の原因調査用プロファイラ | 運用・計測 | サーバー | `1.10.187-neoforge` | [Modrinth](https://modrinth.com/mod/spark/version/HwHxykP9) | `spark-1.10.187-neoforge.jar` |
| Just Enough Items (JEI) | アイテム一覧・クラフトレシピ確認 UI | QoL | 両方 | `31.24.0.132`（beta） | [Modrinth](https://modrinth.com/mod/jei/version/Hod891eG) | `jei-26.3-neoforge-31.24.0.132.jar` |
| Nature’s Compass | 指定バイオームの方角を探せるコンパスを追加 | 探索 | 両方 | `26.3-3.3.1-neoforge` | [Modrinth](https://modrinth.com/mod/natures-compass/version/PijZPpB6) | `NaturesCompass-26.3-3.3.1-neoforge.jar` |
| Explorer’s Compass | 指定建造物の方角を探せるコンパスを追加 | 探索 | 両方 | `26.3-3.3.2-neoforge` | [Modrinth](https://modrinth.com/mod/explorers-compass/version/MhLYpmvJ) | `ExplorersCompass-26.3-3.3.2-neoforge.jar` |
| Sophisticated Storage | アップグレード可能なチェスト・樽を追加 | 収納 | 両方 | `26.3-1.5.137.2257` | [Modrinth](https://modrinth.com/mod/sophisticated-storage/version/pvCYPOBR) | `sophisticatedstorage-26.3-1.5.137.2257.jar` |
| Storage Drawers | 建材などの大量保管に向く引き出し収納を追加 | 収納 | 両方 | `26.3.0.2+neoforge` | [Modrinth](https://modrinth.com/mod/storagedrawers/version/AOJN7xlI) | `StorageDrawers-neoforge-26.3.0.2.jar` |
| RightClickHarvest | 右クリックで農作物の収穫＋植え直しが可能（要 JamLib） | 農業 QoL | サーバー | `4.7.2+26.3.x` | [Modrinth](https://modrinth.com/mod/rightclickharvest/version/HwXYd6F2) | `rightclickharvest-neoforge-4.7.2-26.3.x.jar` |

---

### 前提ライブラリ（lib）一覧

| Mod 名 | 依存している本体 Mod | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|
| Apollib | Tectonic、CliffTree | サーバー | `1.2.5` | [配布元](https://modrinth.com/mod/apollib/version/q0qHjnsK) | `apollib-1.2.5-neoforge-26.3.jar` |
| EpheroLib | Croptopia | 両方 | `1.3.0` | [配布元](https://www.curseforge.com/minecraft/mc-mods/epherolib/files/8913865) | `epherolib-neoforge-26.3-1.3.0.jar` |
| Formations | Formations Overworld | サーバー | `1.0.4` | [配布元](https://modrinth.com/mod/formations/version/WVoUF8Uf) | `formations-1.0.4-neoforge-mc26.3.jar` |
| Sophisticated Core | Sophisticated Backpacks、Sophisticated Storage | 両方 | `26.3-1.5.44.2512` | [Modrinth](https://modrinth.com/mod/sophisticated-core/version/NXUUJZHN) | `sophisticatedcore-26.3-1.5.44.2512.jar` |
| Balm | Waystones | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/balm/version/QcBcRJZb) | `balm-neoforge-26.3-26.3.0.3.jar` |
| Shogi | Waystones | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/shogi/version/wFw6qDQV) | `shogi-neoforge-26.3-26.3.0.3.jar` |
| Amber | Liteminer | 両方 | `11.7.0+26.3` | [Modrinth](https://modrinth.com/mod/amber/version/sgiz7RT6) | `amber-neoforge-11.7.0+26.3.jar` |
| Konfig | Liteminer | 両方 | `0.10.3+26.3` | [Modrinth](https://modrinth.com/mod/konfig/version/QfoTwo3w) | `konfig-neoforge-0.10.3+26.3.jar` |
| Cloth Config API | Building Wands | 両方 | `26.3.161+neoforge` | [Modrinth](https://modrinth.com/mod/cloth-config/version/KWfYVFYi) | `cloth-config-neoforge-26.3.161.jar` |
| Architectury API | CobbleFurnies | 両方 | `22.1.7+neoforge` | [Modrinth](https://modrinth.com/mod/architectury-api/version/qsquQ3dx) | `architectury-neoforge-22.1.7.jar` |
| Athena | CobbleFurnies | 両方 | `4.7.5` | [Modrinth](https://modrinth.com/mod/athena-ctm/version/PF9u2PLP) | `athena-4.7.5.jar` |
| ApexCore | Fantasy’s Furniture | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/apexcore/version/1t3jBUFM) | `apexcore-26.3.4.jar` |
| SuperMartijn642’s Core Lib | Rechiseled | 両方 | `1.1.26d-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/supermartijn642s-core-lib/version/vAR7QKK7) | `supermartijn642corelib-1.1.26d-neoforge-mc26.3.jar` |
| SuperMartijn642’s Config Lib | Rechiseled | 両方 | `1.1.8-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/supermartijn642s-config-lib/version/FWhB6iGJ) | `supermartijn642configlib-1.1.8-neoforge-mc26.3.jar` |
| Puzzles Lib | Stoneworks、Diagonal Fences | 両方 | `26.3.19` | [Modrinth](https://modrinth.com/mod/puzzles-lib/version/CgGKiu2a) | `puzzleslib-v26.3.19-mc26.3.x+neoforge.jar` |
| Cristel Lib | Towns and Towers | サーバー | `neoforge-26.3-3.1.13` | [Modrinth](https://modrinth.com/mod/cristel-lib/version/v197aEhs) | `cristellib-neoforge-26.3-3.1.13.jar` |
| Lithostitched | Terralith、ChoiceTheorem’s Overhauled Village、CliffTree | サーバー | `2.0.6-neoforge-26.3` | [Modrinth](https://modrinth.com/mod/lithostitched/version/sQznZoKs) | `lithostitched-2.0.6-neoforge-26.3.jar` |
| Moog’s Structure Lib | MVS - Moog’s Voyager Structures | サーバー | `3.4.2-neoforge-26.3` | [Modrinth](https://modrinth.com/mod/moogs-structure-lib/version/DyrpWnuR) | `MoogsStructureLib-neoforge-26.3-3.4.2.jar` |
| Resourceful Config | Structure Layout Optimizer | サーバー | `6.0.2` | [Modrinth](https://modrinth.com/mod/resourceful-config/version/qT3EZMil) | `ResourcefulConfig-6.0.2.jar` |
| MezzConfig | Just Enough Items (JEI) | 両方 | `0.7.1`（beta） | [Modrinth](https://modrinth.com/mod/mezzconfig/version/Y5gRtxs4) | `mezz_config-26.3-neoforge-0.7.1-standalone.jar` |
| JamLib | RightClickHarvest | サーバー（この配布構成ではRightClickHarvest用） | `2.3.3+26.3.x` | [Modrinth](https://modrinth.com/mod/jamlib/version/jYhMgSZR) | `jamlib-neoforge-2.3.3-26.3.x.jar` |
