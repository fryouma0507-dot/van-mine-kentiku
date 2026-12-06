## vanmine MOD配布

Minecraft Java Edition 26.3 / NeoForge 26.3.0.119 / Java 25用のMOD構成です。サーバー用と参加者用を `main` ブランチでまとめて管理します。

| 用途 | 配布ディレクトリ | 導入手順・MOD一覧 |
|---|---|---|
| サーバー管理者 | `server/mods/` | [サーバー用README](server/README.md) |
| 参加者 | `client/mods/` | [クライアント用README](client/README.md) |

参加者向けの操作手順は、[画像付きのクライアントMOD導入手順](client/client-installation.hm.md)を参照してください。

### 現在の地形生成構成

サーバー側はBiomes O’ Plentyから **Terralith 2.6.5（Minecraft 26.3用）** に差し替えています。必須のLithostitched 2.0.6は同梱済みです。Terralithはサーバーへの導入だけで地形を生成します。

Biomes O’ Plentyと、その専用ライブラリのTerraBlender・GlitchCoreを両側の配布から除去しています。参加者用クライアントにはTerralithを同梱していません。ローカルで同じ地形の新規ワールドを作る用途は、このクライアント配布の対象外です。

### 今回追加したMOD（2026-12-06）

Croptopia・Farmer’s Delight 26 Neo Ver・Tectonic・Formations Overworld・[W] WildCamps・Immersive Structures・qraftyfied・Geophilic・CliffTreeと、必須前提3件を配置しています。[追加一覧・設定・未確認事項](../../doc/materials/implementation/mod-additions-2026-12-06.hm.md)を参照してください。

`server/config/clifftree.json` をサーバーの同じパスにコピーすると、空の特殊バイオームを無効化します。空色・雲色などの全演出を無効化するものではありません。起動・接続・生成の確認は未実施です。今回の変更は v1.2.0 のZIPに含まれます。

### ネザー・エンドの追加（2026-12-06）

Incendium Legacy 5.5.4+26.3とNullscape 2.0.1+26.3を`server/mods/`へ追加しました。前提ライブラリとクライアント必須MODの追加はありません。その後、一括破壊MODをVeinMiner系からLiteminer（`4.5.2+26.3`＋前提のAmber・Konfig）へ差し替えています。現在はサーバー81 JAR・クライアント56 JARです。[追加一覧・クライアント要件・既存ディメンションの注意](../../doc/materials/implementation/mod-additions-nether-end-2026-12-06.hm.md)を確認してください。対象ワールドの削除・リセット・起動検証は実施していません。一括破壊MOD差し替えおよびサーバー側 `tar.xz` 化を含む最新構成は `v1.3.1` の配布アーカイブに含まれます。

### 配布アーカイブのダウンロード

[Releases](https://github.com/fryouma0507-dot/van-mine-kentiku/releases)で、必要な用途のファイルをダウンロードしてください。初回リリースを公開するまではファイルは表示されません。

| ファイル | 形式 | 内容 |
|---|---|---|
| `vanmine-server.tar.xz` | tar.xz | `server/README.md`・`server/mods/`・`server/config/` |
| `vanmine-client.zip` | ZIP | `client/` 一式（README・画像付き導入手順・画像・MOD） |

展開後、用途に対応する `mods/` の中身を導入先へコピーします。サーバー用は `tar -xf vanmine-server.tar.xz` 等で展開し、同梱の `config/clifftree.json` もコピーします。GitHubが自動表示する `Source code (zip)` はリポジトリ全体なので、上記の用途別アーカイブを選択してください。

### 管理者向け：リリースの作成

1. MODとREADMEの変更を `main` にcommit・pushし、Actionsの `Package and release mods` が成功したことを確認します。
2. 配布するcommitに未使用の `v` 始まりのタグを付けてpushします。例：

   ```bash
   git switch main
   git pull --ff-only origin main
   git tag v1.0.0
   git push origin v1.0.0
   ```

3. GitHub Actionsが2つのアーカイブを検査し、タグ名のGitHub Releaseを作成して添付します。

`main` へのpush・プルリクエスト・Actions画面の `Run workflow` ではアーカイブの生成と検査だけを実行し、リリースは公開しません。公開にはタグのpushが必要です。追加のSecret登録は不要で、GitHub標準のトークンを使います。

同じタグのReleaseがすでに存在すると公開処理は失敗します。配布内容を更新するときは、新しいタグを作成してください。この処理はアーカイブの整合性を検査するもので、Minecraftの起動・接続は検査しません。

### 配布・更新方針

- 各用途の `mods/` にある全JARを、対応するMinecraft環境の `mods/` に配置してください。両方のフォルダを混ぜないでください。
- 共通MODも各ディレクトリに配置し、それぞれ単独でコピーできる構成にしています。共通MODの更新時は両側のバージョンを揃え、各READMEも更新します。
- 配布アーカイブは、`server/`（`tar.xz`）と `client/`（`ZIP`）を個別に圧縮します。Minecraft本体、NeoForge、Java、サーバー起動スクリプト、ワールド、その他の個別設定はこのリポジトリに含みません。CliffTreeの無効化設定のみ `server/config/` に同梱します。
- 旧 `server` ブランチの `12b59b9` にある配布内容を `server/` に移設後、地形生成MODをTerralithへ差し替えています。旧ブランチは削除済みで、配布内容は `main` 内で管理します。

### 検証状況

現在のJAR数はサーバー用81個・クライアント用56個です。過去のサーバー起動完了ログは、Biomes O’ Plentyを含む旧構成に対するものです。
今回の変更では、Terralithの配布元とのファイル照合、Lithostitchedの依存条件、残したMODの必須依存先の同梱、両側のREADME一覧と実ファイルの一致を確認しています。Terralith差し替え後の起動・ワールド生成・サーバー接続は確認していません。

今回追加分は、配布ファイルの整合性・必須依存の同梱・README一覧との一致を静的に確認しています。追加後の実機動作は未確認です。
