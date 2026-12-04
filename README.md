# vanmine-server 構成 Mod 一覧

8GB RAM・同時接続約 10 人を想定した Minecraft Mod サーバーの構成 Mod 一覧です。

## 動作環境

| 項目 | 指定バージョン |
|---|---|
| Minecraft | Java Edition `26.3` |
| Mod ローダー | NeoForge `26.3.0.119`（[配布ページ](https://maven.neoforged.net/releases/net/neoforged/neoforge/26.3.0.119/)） |
| Java | Java 25 |
| 推奨メモリ割り当て | サーバー：`-Xmx6G`（総 RAM 8GB 時） / クライアント：`-Xmx4G`〜`6G` |

> **導入先の読み方**
> - **両方**：サーバーと参加者クライアントの両方に入れる
> - **サーバー**：サーバーの `mods/` のみに入れる
> - **クライアント**：参加者の `mods/` のみに入れる（**サーバーには入れない**）

---

## 本体 Mod 一覧

### バイオーム・四季・冒険インフラ

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク |
|---|---|---|---|---|---|
| Biomes O’ Plenty | 50 種以上の新バイオーム・樹木・植物を追加 | バイオーム拡張 | 両方 | `26.3.0.0.18`（beta） | [Modrinth](https://modrinth.com/mod/biomes-o-plenty/version/Vh96Z5Yo) |
| Ecliptic Seasons | 二十四節気ベースの四季（天候・日照・積雪・作物変化）を追加 | 四季 | 両方 | `0.15.6` | [Modrinth](https://modrinth.com/mod/ecliptic-seasons/version/i7LAJqYh) |
| SeasonHud | 現在の季節を画面 HUD に表示（任意補助） | 四季（補助） | クライアント | `26.3-2.0.12` | [Modrinth](https://modrinth.com/mod/seasonhud/version/waLYnkVF) |
| Sophisticated Backpacks | アップグレード可能な高機能バックパックを追加 | バックパック | 両方 | `26.3-3.26.23.2266` | [Modrinth](https://modrinth.com/mod/sophisticated-backpacks/version/876hPUgq) |
| VeinMiner | つながった鉱石などを一括採掘 | 一括破壊 | サーバー | `2.14.1` | [Modrinth](https://modrinth.com/mod/veinminer/version/6LP7NYWv) |
| VeinMiner Hotkey | キー長押し時の一括破壊＋対象輪郭表示（任意補助） | 一括破壊（補助） | クライアント | `2.14.1` | [Modrinth](https://modrinth.com/mod/veinminer-client/version/78nREeur) |
| GraveStone Mod | 死亡地点に墓を生成し持ち物を保護 | お墓 | 両方 | `neoforge-1.0.41+26.3` | [Modrinth](https://modrinth.com/mod/gravestone-mod/version/9Ns9qBAE) |
| Waystones | 拠点間ワープができる道標・スクロールを追加 | テレポート石 | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/waystones/version/CEfraVFf) |

### 建築・装飾・建築補助

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク |
|---|---|---|---|---|---|
| Macaw’s Furniture | 机・椅子・棚などの家具を追加 | 建築（家具） | 両方 | `3.4.2` | [Modrinth](https://modrinth.com/mod/macaws-furniture/version/uozKZar1) |
| Macaw’s Bridges | 木製・石製など各種の橋を追加 | 建築（外装） | 両方 | `3.1.2` | [Modrinth](https://modrinth.com/mod/macaws-bridges/version/XYmXzoYz) |
| Macaw’s Fences and Walls | 門・柵・壁のバリエーションを追加 | 建築（外装） | 両方 | `1.2.1` | [Modrinth](https://modrinth.com/mod/macaws-fences-and-walls/version/FqeBH5BQ) |
| Macaw’s Roofs | 屋根材を追加 | 建築（外装） | 両方 | `2.3.2` | [Modrinth](https://modrinth.com/mod/macaws-roofs/version/BvcpY8hI) |
| Macaw’s Doors | ドアの種類を追加 | 建築（外装） | 両方 | `1.1.5` | [Modrinth](https://modrinth.com/mod/macaws-doors/version/E2VcPSnN) |
| Macaw’s Windows | 窓・ブラインド・カーテンを追加 | 建築（外装） | 両方 | `2.4.3` | [Modrinth](https://modrinth.com/mod/macaws-windows/version/bR0T8isX) |
| Macaw’s Stairs | 階段のバリエーションを追加 | 建築（外装） | 両方 | `1.0.2` | [Modrinth](https://modrinth.com/mod/macaws-stairs/version/SxwPujmc) |
| Macaw’s Lights and Lamps | 街灯・ランプ・照明器具を追加 | 建築（照明） | 両方 | `1.1.5` | [Modrinth](https://modrinth.com/mod/macaws-lights-and-lamps/version/qpLnrKeQ) |
| Macaw’s Paths and Pavings | 小道・舗装ブロックを追加 | 建築（外装） | 両方 | `1.1.1` | [Modrinth](https://modrinth.com/mod/macaws-paths-and-pavings/version/hQ1wZDL5) |
| CobbleFurnies | 部屋ごとの生活感のある家具を追加 | 建築（家具） | 両方 | `1.2.1-26.3` | [Modrinth](https://modrinth.com/mod/cobblefurnies/version/yov2fVOd) |
| Fantasy’s Furniture | 中世・ファンタジー家具の本体（下記モジュール必須） | 建築（家具） | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/fantasy-furniture/version/fZnGGK9p) |
| Fantasy’s Furniture - Decorations | Fantasy’s Furniture 追加装飾モジュール | 建築（家具） | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-decorations/version/IUyeevfT) |
| Fantasy’s Furniture - Nordic | 北欧風家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-nordic/version/TjXMfXVV) |
| Fantasy’s Furniture - Venthyr | ゴシック調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-venthyr/version/DBwRQrJm) |
| Fantasy’s Furniture - Dunmer | ダークエルフ調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-dunmer/version/jyHPSLZ1) |
| Fantasy’s Furniture - Bone | 骨系家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-bone/version/L43e5rsa) |
| Fantasy’s Furniture - Royal | 王室調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-royal/version/YORw9Nwf) |
| Fantasy’s Furniture - Necrolord | ネクロ調家具モジュール | 建築（家具） | 両方 | `26.3.3` | [Modrinth](https://modrinth.com/mod/fantasys-furniture-necrolord/version/MuSYteTD) |
| Rechiseled | 600 種以上の装飾ブロックと接続テクスチャを追加 | 建築（建材） | 両方 | `1.2.6a-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/rechiseled/version/63RbtVZs) |
| Stoneworks | バニラ石材系の建築ブロックバリエーションを追加 | 建築（建材） | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/stoneworks/version/5olPmMQu) |
| Diagonal Fences | フェンスの斜め接続に対応 | 建築（細部） | 両方 | `26.3.0` | [Modrinth](https://modrinth.com/mod/diagonal-fences/version/W0cmNrxC) |
| Dawn of Time | 和風・西洋など文化様式別の建材 400 種以上を追加 | 建築（建材） | 両方 | `1.11.0` | [Modrinth](https://modrinth.com/mod/dawn-of-time/version/Kof3PABy) |
| Building Wands | 範囲設置・延長・コピペができる建築補助の杖を追加 | 建築補助 | 両方 | `3.3.2_release_neoforge_26.3` | [Modrinth](https://modrinth.com/mod/building-wands/version/LueLVy7e) |
| Effortless Building | 対称ミラー・壁/床/円/球の一括配置・Undo/Redo | 建築補助 | 両方 | `4.3` | [Modrinth](https://modrinth.com/mod/effortless-building/version/JblZjSyo) |
| Camera Mod | ゲーム内で写真を撮影し額縁やアルバムに飾れる | 演出・建築 | 両方 | `neoforge-1.1.10+26.3` | [Modrinth](https://modrinth.com/mod/camera-mod/version/Mgwc125T) |

### 自然生成の建造物

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク |
|---|---|---|---|---|---|
| Explorify | バニラ調の小〜中規模建造物を追加 | 建造物 | サーバー | `v1.6.6` | [Modrinth](https://modrinth.com/mod/explorify/version/oyrAnNG8) |
| Towns and Towers | 新しい村・前哨基地・海上の船などを追加 | 建造物（村） | サーバー | `1.13.13` | [Modrinth](https://modrinth.com/mod/towns-and-towers/version/vHZIKy6e) |
| ChoiceTheorem’s Overhauled Village | バイオームに適応した大規模な村・前哨基地を追加 | 建造物（村） | サーバー | `4.2.2b` | [Modrinth](https://modrinth.com/mod/ct-overhaul-village/version/lJkQTrca) |
| MVS - Moog’s Voyager Structures | 130 種以上のバニラ調構造物を追加 | 建造物 | サーバー | `5.1.3` | [Modrinth](https://modrinth.com/mod/moogs-voyager-structures/version/PiFoSPXI) |
| Sparse Structures | 多数の構造物 Mod 併用時の生成間隔を調整 | 建造物（最適化） | サーバー | `3.1.5` | [Modrinth](https://modrinth.com/mod/sparsestructures/version/ldvQuWyy) |
| Structure Layout Optimizer | Jigsaw 構造物の生成処理を高速化 | 建造物（最適化） | サーバー | `1.1.5+26.3-neoforge` | [Modrinth](https://modrinth.com/mod/structure-layout-optimizer/version/R4Ik6KlW) |

### 軽量化・運用・収納・QoL

| Mod 名 | 概要 | 枠 | 導入先 | バージョン | 配布リンク |
|---|---|---|---|---|---|
| FerriteCore | メモリ使用量を削減 | 軽量化 | 両方 | `9.0.0-neoforge` | [Modrinth](https://modrinth.com/mod/ferrite-core/version/LtVvw4uS) |
| Clumps | 経験値オーブを統合してエンティティ負荷を軽減 | 軽量化 | 両方 | `26.3.2` | [Modrinth](https://modrinth.com/mod/clumps/version/kV095inH) |
| Alternate Current | レッドストーン回路の計算を最適化 | 軽量化 | サーバー | `neoforge-mc26.3-1.9.0` | [Modrinth](https://modrinth.com/mod/alternate-current/version/wmoZzY3I) |
| Packet Fixer | ネットワークパケットサイズ超過エラーを回避 | 通信安定 | 両方 | `3.3.7` | [Modrinth](https://modrinth.com/mod/packet-fixer/version/Fq2YuqLr) |
| Chunky | チャンクの事前生成による探索ラグ軽減 | 運用 | サーバー | `1.5.66` | [Modrinth](https://modrinth.com/mod/chunky/version/sDFaDSkE) |
| spark | TPS・メモリ負荷の原因調査用プロファイラ | 運用・計測 | サーバー | `1.10.187-neoforge` | [Modrinth](https://modrinth.com/mod/spark/version/HwHxykP9) |
| Just Enough Items (JEI) | アイテム一覧・クラフトレシピ確認 UI | QoL | 両方 | `31.24.0.132`（beta） | [Modrinth](https://modrinth.com/mod/jei/version/Hod891eG) |
| Nature’s Compass | 指定バイオームの方角を探せるコンパスを追加 | 探索 | 両方 | `26.3-3.3.1-neoforge` | [Modrinth](https://modrinth.com/mod/natures-compass/version/PijZPpB6) |
| Explorer’s Compass | 指定建造物の方角を探せるコンパスを追加 | 探索 | 両方 | `26.3-3.3.2-neoforge` | [Modrinth](https://modrinth.com/mod/explorers-compass/version/MhLYpmvJ) |
| Sophisticated Storage | アップグレード可能なチェスト・樽を追加 | 収納 | 両方 | `26.3-1.5.137.2257` | [Modrinth](https://modrinth.com/mod/sophisticated-storage/version/pvCYPOBR) |
| Storage Drawers | 建材などの大量保管に向く引き出し収納を追加 | 収納 | 両方 | `26.3.0.2+neoforge` | [Modrinth](https://modrinth.com/mod/storagedrawers/version/AOJN7xlI) |
| RightClickHarvest | 右クリックで農作物の収穫＋植え直しが可能 | 農業 QoL | サーバー | `4.7.2+26.3.x` | [Modrinth](https://modrinth.com/mod/rightclickharvest/version/HwXYd6F2) |

---

## 前提ライブラリ（lib）一覧

| Mod 名 | 依存している本体 Mod | 導入先 | バージョン | 配布リンク |
|---|---|---|---|---|
| TerraBlender | Biomes O’ Plenty | 両方 | `26.3.0.0.9`（beta） | [Modrinth](https://modrinth.com/mod/terrablender/version/Vmc9zVfq) |
| GlitchCore | Biomes O’ Plenty | 両方 | `26.3.0.0.5`（beta） | [Modrinth](https://modrinth.com/mod/glitchcore/version/pQgy3bfh) |
| Sophisticated Core | Sophisticated Backpacks、Sophisticated Storage | 両方 | `26.3-1.5.44.2512` | [Modrinth](https://modrinth.com/mod/sophisticated-core/version/NXUUJZHN) |
| Balm | Waystones | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/balm/version/QcBcRJZb) |
| Shogi | Waystones | 両方 | `26.3.0.3+neoforge-26.3` | [Modrinth](https://modrinth.com/mod/shogi/version/wFw6qDQV) |
| KotlinLangForge | VeinMiner、VeinMiner Hotkey | 両方（Hotkey なしならサーバー） | `2.20.1-k2.5.0-3.1+neoforge` | [Modrinth](https://modrinth.com/mod/kotlin-lang-forge/version/JKB9DXEq) |
| Cloth Config API | Building Wands | 両方 | `26.3.161+neoforge` | [Modrinth](https://modrinth.com/mod/cloth-config/version/KWfYVFYi) |
| Architectury API | CobbleFurnies | 両方 | `22.1.7+neoforge` | [Modrinth](https://modrinth.com/mod/architectury-api/version/qsquQ3dx) |
| Athena | CobbleFurnies | クライアント | `4.7.5` | [Modrinth](https://modrinth.com/mod/athena-ctm/version/PF9u2PLP) |
| ApexCore | Fantasy’s Furniture | 両方 | `26.3.4` | [Modrinth](https://modrinth.com/mod/apexcore/version/1t3jBUFM) |
| SuperMartijn642’s Core Lib | Rechiseled | 両方 | `1.1.26d-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/supermartijn642s-core-lib/version/vAR7QKK7) |
| SuperMartijn642’s Config Lib | Rechiseled | 両方 | `1.1.8-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/supermartijn642s-config-lib/version/FWhB6iGJ) |
| Fusion (Connected Textures) | Rechiseled、Dawn of Time | クライアント | `1.3.16a-neoforge-mc26.3` | [Modrinth](https://modrinth.com/mod/fusion-connected-textures/version/nyY8l8va) |
| Puzzles Lib | Stoneworks、Diagonal Fences | 両方 | `26.3.19` | [Modrinth](https://modrinth.com/mod/puzzles-lib/version/CgGKiu2a) |
| Cristel Lib | Towns and Towers | サーバー | `neoforge-26.3-3.1.13` | [Modrinth](https://modrinth.com/mod/cristel-lib/version/v197aEhs) |
| Lithostitched | ChoiceTheorem’s Overhauled Village | サーバー | `2.0.6-neoforge-26.3` | [Modrinth](https://modrinth.com/mod/lithostitched/version/sQznZoKs) |
| Moog’s Structure Lib | MVS - Moog’s Voyager Structures | サーバー | `3.4.2-neoforge-26.3` | [Modrinth](https://modrinth.com/mod/moogs-structure-lib/version/DyrpWnuR) |
| Resourceful Config | Structure Layout Optimizer | サーバー | `6.0.2` | [Modrinth](https://modrinth.com/mod/resourceful-config/version/qT3EZMil) |
| MezzConfig | Just Enough Items (JEI) | 両方 | `0.7.1`（beta） | [Modrinth](https://modrinth.com/mod/mezzconfig/version/Y5gRtxs4) |
# van-mine-kentiku
# van-mine-kentiku
# van-mine-kentiku
