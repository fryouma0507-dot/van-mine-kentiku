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

### ZIPのダウンロード

[Releases](https://github.com/fryouma0507-dot/van-mine-kentiku/releases)で、必要な用途のZIPをダウンロードしてください。初回リリースを公開するまではZIPは表示されません。

| ファイル | 内容 |
|---|---|
| `vanmine-server.zip` | `server/README.md` と `server/mods/` |
| `vanmine-client.zip` | `client/` 一式（README・画像付き導入手順・画像・MOD） |

解凍後、用途に対応する `mods/` の中身を導入先へコピーします。GitHubが自動表示する `Source code (zip)` はリポジトリ全体なので、上記の用途別ZIPを選択してください。

### 管理者向け：リリースの作成

1. MODとREADMEの変更を `main` にcommit・pushし、Actionsの `Package and release mods` が成功したことを確認します。
2. 配布するcommitに未使用の `v` 始まりのタグを付けてpushします。例：

   ```bash
   git switch main
   git pull --ff-only origin main
   git tag v1.0.0
   git push origin v1.0.0
   ```

3. GitHub Actionsが2つのZIPを検査し、タグ名のGitHub Releaseを作成してZIPを添付します。

`main` へのpush・プルリクエスト・Actions画面の `Run workflow` ではZIPの生成と検査だけを実行し、リリースは公開しません。公開にはタグのpushが必要です。追加のSecret登録は不要で、GitHub標準のトークンを使います。

同じタグのReleaseがすでに存在すると公開処理は失敗します。配布内容を更新するときは、新しいタグを作成してください。この処理はZIPの整合性を検査するもので、Minecraftの起動・接続は検査しません。

### 配布・更新方針

- 各用途の `mods/` にある全JARを、対応するMinecraft環境の `mods/` に配置してください。両方のフォルダを混ぜないでください。
- 共通MODも各ディレクトリに配置し、それぞれ単独でコピーできる構成にしています。共通MODの更新時は両側のバージョンを揃え、各READMEも更新します。
- ZIPで配布する場合は、`server/` と `client/` を個別に圧縮します。Minecraft本体、NeoForge、Java、サーバー起動スクリプト、ワールド、個別設定はこのリポジトリに含みません。
- 旧 `server` ブランチの `12b59b9` にある配布内容を `server/` に移設後、地形生成MODをTerralithへ差し替えています。旧ブランチは削除済みで、配布内容は `main` 内で管理します。

### 検証状況

現在のJAR数はサーバー用66個・クライアント用53個です。過去のサーバー起動完了ログは、Biomes O’ Plentyを含む旧構成に対するものです。
今回の変更では、Terralithの配布元とのファイル照合、Lithostitchedの依存条件、残したMODの必須依存先の同梱、両側のREADME一覧と実ファイルの一致を確認しています。Terralith差し替え後の起動・ワールド生成・サーバー接続は確認していません。
