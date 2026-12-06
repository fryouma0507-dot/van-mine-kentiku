---
title: "vanmine クライアントMOD導入手順"
description: "NeoForgeのインストールからクライアントMODの配置、サーバー接続までの画像付き手順"
author: "GPT-6"
date: 2026-12-06
version: "0.1.0"
status: draft
---

## vanmine クライアントMOD導入手順

vanmineサーバーに参加するために、NeoForge（MODを読み込むためのソフトウェア）と参加者用MODを導入します。Windows・macOSの公式Minecraft Launcherを使用する方向けの手順です。

### 事前に準備するもの

- Minecraft Java Editionをプレイできるアカウントと、インストール済みのMinecraft Launcher。
- Java 25。NeoForgeのインストーラーを実行するために必要です。現在の配布構成は[クライアント用README](README.md)に記載しています。
- Discordで案内されたサーバーアドレス。

この配布で使用するバージョンは次のとおりです。ダウンロード画面で別のバージョンが表示されても、下表に合わせてください。

| 項目 | 使用するバージョン |
|---|---|
| Minecraft | Java Edition 26.3 |
| NeoForge | 26.3.0.119 |
| Java | 25 |

> 画像はWindowsとmacOSの画面が混在しています。画面内のユーザー名やフォルダーパスは例です。自分のPCの場所を指定してください。

## 1. NeoForgeをダウンロードする

1. [NeoForge公式サイト](https://neoforged.net/)にアクセスします。
2. 「Minecraft Version」を **26.3**、「NeoForge Version」を **26.3.0.119** に設定します。
3. 「Click Here to Download Installer」をクリックし、インストーラー（`.jar` ファイル）をダウンロードします。

![Minecraft 26.3とNeoForge 26.3.0.119を選択したダウンロード画面](assets/client-installation/neoforge-download.png)

## 2. NeoForgeをインストールする

1. Minecraft Launcherを一度起動し、ログインを済ませます。Minecraftをまだ起動したことがない場合は、Java Editionの **26.3** を一度起動して終了します。
2. Minecraft本体とMinecraft Launcherを終了します。
3. ダウンロードフォルダーから、先ほどダウンロードしたインストーラーを開きます。
4. バージョンが **neoforge-26.3.0.119**、選択項目が **Install client** になっていることを確認します。インストール先は、通常は自動入力されたMinecraftのフォルダーを使用します。
5. 「Proceed」をクリックします。完了メッセージが表示されたら「OK」をクリックします。

![NeoForgeインストーラーでInstall clientを選択した画面。下部にはランチャープロファイル不足の警告が表示されています](assets/client-installation/neoforge-installer.png)

> **画像の赤い警告が出た場合**：この画像は正常完了時の画面ではありません。「The directory is missing a launcher profile. Please run the Minecraft launcher first」は、指定先にランチャーのプロファイルが見つからないという意味です。Minecraft Launcherの初回起動・ログインを済ませ、インストール先が実際のMinecraftのフォルダーと一致しているか確認してから、インストーラーを開き直してください。

## 3. vanmine専用の起動構成を作成する

1. Minecraft Launcherを開き、「Minecraft: Java Edition」の「起動構成」を開きます。
2. 「新規作成」をクリックします。NeoForgeの起動構成がすでにある場合は、その構成の「編集」から設定することもできます。
3. 次の項目を設定し、「作成」または「保存」をクリックします。

| 項目 | 設定内容 |
|---|---|
| 名前 | `vanmine` など、自分が判別できる名前 |
| バージョン | `release neoforge-26.3.0.119` |
| ゲームディレクトリ | vanmine専用に用意したフォルダーを「参照」から指定 |

![名前・NeoForgeのバージョン・ゲームディレクトリを指定する起動構成の編集画面](assets/client-installation/launcher-installation-settings.png)

**ゲームディレクトリは、MODや設定、ワールドなどを保存するフォルダーです。** ほかの環境と混ざらないよう、vanmine専用の空フォルダーを用意します。例えば、ホームフォルダー内に `Minecraft/vanmine` を作成して指定します。

画像では `.minecraft` 内のフォルダーを指定していますが、[NeoForge公式の導入ガイド](https://docs.neoforged.net/user/docs/client/)に沿って、標準の `.minecraft` フォルダーの外に専用フォルダーを用意することを推奨します。既存環境とMODや設定が混ざるのを避けられます。

## 4. 一度Minecraftを起動する

1. 先ほど作成したvanmine用の起動構成を選び、「プレイ」をクリックします。
2. Minecraftのタイトル画面が表示されるまで待ちます。この初回起動で、ゲームディレクトリに `mods` などのフォルダーが作成されます。
3. タイトル画面まで起動したことを確認し、Minecraftを終了します。

起動を待っている間に、次の手順のZIPダウンロードと解凍を進めても構いません。**MODフォルダーを入れ替える前に、Minecraft本体を必ず終了してください。**

## 5. クライアント用MODをダウンロード・解凍する

1. [vanmineの最新リリース](https://github.com/fryouma0507-dot/van-mine-kentiku/releases/latest)を開きます。
2. 「Assets」から **`vanmine-client.zip`** をダウンロードします。`vanmine-server.tar.xz` や `Source code (zip)` は選択しません。
3. ダウンロードしたZIPを解凍します。

| OS | 解凍方法 |
|---|---|
| Windows | ZIPを右クリックし、「すべて展開」を選択して展開します。ZIPを開いて中身を見るだけではなく、展開を完了してください。 |
| macOS | ZIPをダブルクリックして解凍します。すでに自動解凍されている場合は、解凍済みフォルダーを開きます。 |

解凍した場所から `client` フォルダーを探して開き、その中に `mods` フォルダーがあることを確認します。解凍アプリによっては、さらに外側に `vanmine-client` などのフォルダーが作成されます。

```text
解凍した場所/
└── client/
    ├── README.md
    └── mods/          ← このフォルダーをコピーします
        └── … .jar
```

## 6. 専用環境のmodsフォルダーを入れ替える

1. Minecraft本体が終了していることを確認します。
2. Minecraft Launcherの「起動構成」に戻り、vanmine用の構成にある **フォルダーアイコン** をクリックします。

   ![vanmine用の起動構成にある「起動構成フォルダを開く」ボタン](assets/client-installation/launcher-open-folder.png)

   フォルダーアイコンの拡大図です。

   ![クリックするフォルダーアイコンの拡大図](assets/client-installation/launcher-folder-icon.png)

3. エクスプローラー（Windows）またはFinder（macOS）が開きます。手順3で指定した **vanmine専用のゲームディレクトリ** であることを確認します。
4. その中の `mods` フォルダーを削除します。既存のMODが入っている場合は、必要に応じて別の場所へバックアップしてから削除してください。`mods` がない場合は、そのまま次へ進みます。
5. 手順5で解凍した **`client` の中の `mods` フォルダーごと**、ゲームディレクトリへコピーします。
6. 配置後、ゲームディレクトリ直下の `mods` を開くと `.jar` ファイルが並んでいることを確認します。

```text
vanmine専用のゲームディレクトリ/
├── mods/
│   ├── … .jar
│   └── … .jar
└── …
```

> `mods/mods/` や `client/mods/` という二重の階層にしないでください。配置先は **ゲームディレクトリ直下の `mods`** です。削除するのは専用環境内の `mods` だけです。ゲームディレクトリ全体や `saves`（ワールド保存用フォルダー）は削除しません。

## 7. Minecraftを起動し、サーバーに接続する

1. Minecraft Launcherで、vanmine用の起動構成を選び「プレイ」をクリックします。
2. タイトル画面が表示されたら「マルチプレイ」を選びます。確認画面が表示された場合は、内容を確認して進みます。
3. 「サーバーを追加」をクリックし、サーバー名に `vanmine` などの名前を入力します。
4. 「サーバーアドレス」に、**Discordで案内されたアドレス**を入力します。ポート番号も案内されている場合は、`アドレス:ポート番号` の形式で入力します。
5. 「完了」をクリックし、追加したサーバーを選択して「サーバーに接続」をクリックします。
6. サーバーのワールドに入れたら、導入完了です。

## うまくいかない場合

| 症状 | 確認すること |
|---|---|
| インストーラーが開かない | Java 25がインストールされているか確認します。エラーが出る場合は、表示された内容を控えます。 |
| NeoForgeの起動構成が表示されない | インストール完了後にLauncherを開き直し、「起動構成」でMODを使用する構成が非表示になっていないか確認します。 |
| `mods` フォルダーがない | 指定した専用フォルダーで、NeoForgeの起動構成を一度起動したか確認します。通常版Minecraftの起動では、この手順の代わりになりません。 |
| 起動時にMODの不足・重複が表示される | `vanmine-client.zip` の `client/mods/` を丸ごと配置し、旧MODと混在していないか確認します。 |
| サーバーに接続できない | Discordのアドレス、使用バージョン、配布ZIPが案内どおりか確認します。解消しない場合は、エラー画面の内容を管理者に伝えます。 |

## 未確定・確認事項

- この文書は、提供されたフロー・画像と既存READMEに基づく叩き台です。実際のPCでの一連のインストール・サーバー接続は未検証です。
- Discordのアドレスの掲載先（チャンネル・メッセージURL）は未確定です。この文書には接続先アドレスを掲載していません。
