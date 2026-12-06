## vanmine クライアント用MOD構成

このディレクトリの `mods/` にある56個のJARが、クライアント用の配布内容です。

[Terralithを使用するサーバー構成](../server/README.md)に接続する参加者用の配布フォルダです。サーバー用フォルダをそのままコピーせず、このフォルダを使用します。

### 導入手順

初めて導入する方は、[画像付きのクライアントMOD導入手順](client-installation.hm.md)を参照してください。NeoForgeのダウンロードから、専用環境の作成・MODの配置・サーバー接続まで説明しています。

1. Java 25とMinecraft Java Edition 26.3用のNeoForge 26.3.0.119で、専用のゲームプロファイルを作成します。
2. ゲームを終了し、そのプロファイルのゲームディレクトリにある `mods/` に、この `mods/` の全JARを配置します。別バージョンのMODと混在させないでください。
3. メモリ割り当てを `-Xmx4G`〜`6G` を目安に設定します。PC全体のメモリに余裕を残してください。
4. NeoForgeのプロファイルで起動し、サーバーへ接続します。接続先アドレスは管理者に確認してください。

### 構成上の注意

- サーバーへ追加したIncendium Legacy・Nullscapeについて、クライアント側の必須追加MODはありません。任意のSparklesリソースパックは同梱していません。[追加記録](../../../doc/materials/implementation/mod-additions-nether-end-2026-12-06.hm.md)を参照してください。

- 今回はCroptopia・Farmer’s Delight 26 Neo Ver・EpheroLibの3件を追加しています。地形・構造物生成の追加MODはサーバー側のみです。[今回の追加記録](../../../doc/materials/implementation/mod-additions-2026-12-06.hm.md)を参照してください。

- Biomes O’ Plenty・TerraBlender・GlitchCoreを除去し、Terralithを使用するサーバーへの接続用構成に揃えています。
- Terralithはサーバー側で地形生成を行うため、サーバーに接続するだけならクライアントへの追加は不要です。このクライアント配布にTerralithとその専用依存ライブラリは同梱していません。ローカルで同じ地形の新規ワールドを作る場合は、TerralithとLithostitchedを別途導入してください。
- SeasonHud、VeinMiner Hotkey、Fusionを同梱しています。
- VeinMiner Hotkey 2.14.1は本体を必須指定しているため、VeinMinerとKotlinLangForgeも同梱しています。
- Chunky・sparkなどのサーバー運用用MOD、構造物生成専用MODとその専用ライブラリ、RightClickHarvestとJamLibは含めていません。
- FerriteCore・Clumps・Packet Fixerと、共通コンテンツの依存ライブラリは含めています。
- ゲーム起動・サーバー接続・SeasonHudの表示を含むゲーム内の動作は未確認です。

### 対応バージョン

| 項目 | バージョン |
|---|---|
| Minecraft | Java Edition 26.3 |
| MODローダー | [NeoForge 26.3.0.119](https://maven.neoforged.net/releases/net/neoforged/neoforge/26.3.0.119/) |
| Java | 25 |

導入先の「両方」はサーバーとクライアントの双方、「サーバー」「クライアント」はそれぞれの導入先を示します。下表には、この配布に実際に含むMODだけを掲載しています。

### 本体 Mod 一覧

#### 今回追加した料理・地形・構造物

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| Farmer’s Delight 26 Neo Ver | 農業・調理の拡張（非公式移植） | 料理・農業 | 両方 | `1.3.3-fix10` | [配布元](https://www.curseforge.com/minecraft/mc-mods/farmers-delight-26-neo-ver/files/9840462) | `FarmersDelight-26.3-1.3.3-fix10.jar` |
| Croptopia | 作物・果樹・料理の追加 | 料理・農業 | 両方 | `4.3.3` | [配布元](https://www.curseforge.com/minecraft/mc-mods/croptopia/files/9636330) | `croptopia-neoforge-26.3-4.3.3.jar` |


#### バイオーム・四季・冒険インフラ

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| Ecliptic Seasons | 二十四節気ベースの四季（天候・日照・積雪・作物変化）を追加 | 四季 | 両方 | `0.15.6` | [Modrinth](https://modrinth.com/mod/ecliptic-seasons/version/i7LAJqYh) | `EclipticSeasons-26.3-neoforge-0.15.6.jar` |
| SeasonHud | 現在の季節を画面 HUD に表示（任意補助） | 四季（補助） | クライアント | `26.3-2.0.12` | [Modrinth](https://modrinth.com/mod/seasonhud/version/waLYnkVF) | `seasonhud-neoforge-26.3-2.0.12.jar` |
| Sophisticated Backpacks | アップグレード可能な高機能バックパックを追加 | バックパック | 両方 | `26.3-3.26.23.2266` | [Modrinth](https://modrinth.com/mod/sophisticated-backpacks/version/876hPUgq) | `sophisticatedbackpacks-26.3-3.26.23.2266.jar` |
| VeinMiner | つながった鉱石などを一括採掘 | 一括破壊 | 両方（Hotkeyの必須依存） | `2.14.1` | [Modrinth](https://modrinth.com/mod/veinminer/version/6LP7NYWv) | `veinminer-neoforge-2.14.1.jar` |
| VeinMiner Hotkey | キー長押し時の一括破壊＋対象輪郭表示（任意補助） | 一括破壊（補助） | クライアント | `2.14.1` | [Modrinth](https://modrinth.com/mod/veinminer-client/version/78nREeur) | `veinminer-client-neoforge-2.14.1.jar` |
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

#### 軽量化・運用・収納・QoL

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|---|
| FerriteCore | メモリ使用量を削減 | 軽量化 | 両方 | `9.0.0-neoforge` | [Modrinth](https://modrinth.com/mod/ferrite-core/version/LtVvw4uS) | `ferritecore-9.0.0-neoforge.jar` |
| Clumps | 経験値オーブを統合してエンティティ負荷を軽減 | 軽量化 | 両方 | `26.3.2` | [Modrinth](https://modrinth.com/mod/clumps/version/kV095inH) | `Clumps-neoforge-26.3-26.3.2.jar` |
| Packet Fixer | ネットワークパケットサイズ超過エラーを回避 | 通信安定 | 両方 | `3.3.7` | [Modrinth](https://modrinth.com/mod/packet-fixer/version/Fq2YuqLr) | `PacketFixer-neoforge-3.3.7.jar` |
| Just Enough Items (JEI) | アイテム一覧・クラフトレシピ確認 UI | QoL | 両方 | `31.24.0.132`（beta） | [Modrinth](https://modrinth.com/mod/jei/version/Hod891eG) | `jei-26.3-neoforge-31.24.0.132.jar` |
| Nature’s Compass | 指定バイオームの方角を探せるコンパスを追加 | 探索 | 両方 | `26.3-3.3.1-neoforge` | [Modrinth](https://modrinth.com/mod/natures-compass/version/PijZPpB6) | `NaturesCompass-26.3-3.3.1-neoforge.jar` |
| Explorer’s Compass | 指定建造物の方角を探せるコンパスを追加 | 探索 | 両方 | `26.3-3.3.2-neoforge` | [Modrinth](https://modrinth.com/mod/explorers-compass/version/MhLYpmvJ) | `ExplorersCompass-26.3-3.3.2-neoforge.jar` |
| Sophisticated Storage | アップグレード可能なチェスト・樽を追加 | 収納 | 両方 | `26.3-1.5.137.2257` | [Modrinth](https://modrinth.com/mod/sophisticated-storage/version/pvCYPOBR) | `sophisticatedstorage-26.3-1.5.137.2257.jar` |
| Storage Drawers | 建材などの大量保管に向く引き出し収納を追加 | 収納 | 両方 | `26.3.0.2+neoforge` | [Modrinth](https://modrinth.com/mod/storagedrawers/version/AOJN7xlI) | `StorageDrawers-neoforge-26.3.0.2.jar` |

---

### 前提ライブラリ（lib）一覧

| Mod 名 | 依存している本体 Mod | 導入先 | バージョン | 配布リンク | ファイル名 |
|---|---|---|---|---|---|
| EpheroLib | Croptopia | 両方 | `1.3.0` | [配布元](https://www.curseforge.com/minecraft/mc-mods/epherolib/files/8913865) | `epherolib-neoforge-26.3-1.3.0.jar` |
| Sophisticated Core | Sophisticated Backpacks、Sophisticated Storage | 両方 | `26.3-1.5.44.2512` | [Modrinth](https://modrinth.com/mod/sophisticated-core/version/NXUUJZHN) | `sophisticatedcore-26.3-1.5.44.2512.jar` |
| Balm | Waystones | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/balm/version/QcBcRJZb) | `balm-neoforge-26.3-26.3.0.3.jar` |
| Shogi | Waystones | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/shogi/version/wFw6qDQV) | `shogi-neoforge-26.3-26.3.0.3.jar` |
| KotlinLangForge | VeinMiner、VeinMiner Hotkey | 両方（Hotkey なしならサーバー） | `2.20.1-k2.5.0-3.1+neoforge` | [Modrinth](https://modrinth.com/mod/kotlin-lang-forge/version/JKB9DXEq) | `KotlinLangForge-2.20.1-k2.5.0-3.1+neoforge.jar` |
| Cloth Config API | Building Wands | 両方 | `26.3.161+neoforge` | [Modrinth](https://modrinth.com/mod/cloth-config/version/KWfYVFYi) | `cloth-config-neoforge-26.3.161.jar` |
| Architectury API | CobbleFurnies | 両方 | `22.1.7+neoforge` | [Modrinth](https://modrinth.com/mod/architectury-api/version/qsquQ3dx) | `architectury-neoforge-22.1.7.jar` |
| Athena | CobbleFurnies | 両方 | `4.7.5` | [Modrinth](https://modrinth.com/mod/athena-ctm/version/PF9u2PLP) | `athena-4.7.5.jar` |
| ApexCore | Fantasy’s Furniture | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/apexcore/version/1t3jBUFM) | `apexcore-26.3.4.jar` |
| SuperMartijn642’s Core Lib | Rechiseled | 両方 | `1.1.26d-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/supermartijn642s-core-lib/version/vAR7QKK7) | `supermartijn642corelib-1.1.26d-neoforge-mc26.3.jar` |
| SuperMartijn642’s Config Lib | Rechiseled | 両方 | `1.1.8-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/supermartijn642s-config-lib/version/FWhB6iGJ) | `supermartijn642configlib-1.1.8-neoforge-mc26.3.jar` |
| Fusion (Connected Textures) | Rechiseled、Dawn of Time | クライアント | `1.3.16a-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/fusion-connected-textures/version/nyY8l8va) | `fusion-1.3.16a-neoforge-mc26.3.jar` |
| Puzzles Lib | Stoneworks、Diagonal Fences | 両方 | `26.3.19` | [Modrinth](https://modrinth.com/mod/puzzles-lib/version/CgGKiu2a) | `puzzleslib-v26.3.19-mc26.3.x+neoforge.jar` |
| MezzConfig | Just Enough Items (JEI) | 両方 | `0.7.1`（beta） | [Modrinth](https://modrinth.com/mod/mezzconfig/version/Y5gRtxs4) | `mezz_config-26.3-neoforge-0.7.1-standalone.jar` |
