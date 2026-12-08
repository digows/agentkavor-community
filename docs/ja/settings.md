---
id: settings
title: "Kavor の Settings：カテゴリ、スコープ、データ保持"
description: Kavor の各設定の場所を探し、それが Workspace だけに適用されるか Kavor 全体に適用されるかを確認して、データを保存しておく期間を管理します。
kind: guide
lastReviewedAt: 2026-12-06
canonicalUrl: https://agentkavor.com/ja/docs/settings
---

# Kavor の Settings：カテゴリ、スコープ、データ保持

Settings は Kavor の設定を 1 つのウィンドウにまとめたものです。左の列では、開いている Workspace に適用される設定と
Kavor 全体に適用される設定が分かれています。**Storage & retention** ページでは、データの種類ごとに使っている容量と
保存期間を確認できます。

## Settings を開く

Workspace のヘッダーにある **Settings** ボタンをクリックします。ウィンドウはアプリの上に開き、**×**、**Esc**、
またはウィンドウの外側のクリックで閉じます。

初回は **Details & roots** で開きます。それ以降は、最後に使ったカテゴリで開きます。

アップデートの準備ができると、**System** カテゴリにシアンの点が表示されます。ヘッダーのボタンには、引き続き
アップデートのインジケーターが表示されます。

## Workspace に適用される設定と Kavor 全体に適用される設定

左の列には 2 つのグループがあります。

- **WORKSPACE**：すぐ下に、開いている Workspace の名前が表示されます。ここにある設定は、その Workspace にだけ
  適用されます。
- **KAVOR**：ここにある設定は、すべての Workspaces に適用されます。

各ページのサブタイトルもスコープを示します。Details & roots では "Applies to" に続けて Workspace 名、Kavor グループの
ページでは "Applies to all Workspaces" と表示されます。

設定のスコープが、その設定が置かれたページのスコープと異なる場合は、設定名の横に **This Workspace** バッジが
付きます。現在これに該当するのは、Appearance & performance の **Workspace effects** だけです。ページ自体は Kavor 全体に
適用されますが、効果は Workspace ごとに保存されます。

## カテゴリ

| カテゴリ | グループ | 内容 |
| --- | --- | --- |
| **Details & roots** | Workspace | **Workspace details**（ヘッダーと Workspace セレクターに表示される名前、および Workspace のルートフォルダー）、**Documentation roots**、**Diagrams folder**。 |
| **Appearance & performance** | Kavor | Kavor 全体でオプションの効果を制限する **Performance profile** と、Workspace ごとに保存される **Workspace effects**。**Reduced**、および描画が制限されているときの **Auto** では、新しい Terminal の履歴を 2,000 行まで保持し、Terminal 内に画像を表示しません。 |
| **Agents** | Kavor | アイドル状態の CodingAgents の休止。 |
| **Web Browser** | Kavor | Web Browsers が共有するプロファイルの履歴、キャッシュ済みファイル、Cookie、サイトデータを消去する **Browser data**、記憶された回答の一覧で、ここから確認と取り消しができる **Site permissions**、そしてバックグラウンドのページの休止。 |
| **Storage & retention** | Kavor | データの種類ごとの保持上限と手動クリーンアップ。[Storage & retention](#storage-retention) を参照してください。 |
| **Privacy** | Kavor | システム通知に表示する、agent の最後の応答のプレビューと、匿名の使用状況・パフォーマンス分析の送信。 |
| **System** | Kavor | **Background operation**、**Software update**（**Include unstable releases** を含む）、ビルド情報。 |

設定の置き場所が変わっても、その動作は変わっていません。どの設定も、これまでどおり保存され、適用されます。

roots と Diagrams のフォルダーについては、[Specification](./specification.md#documentation-rootsでspecificationsとdiagramsを整理する)
と [Diagram](./diagrams.md) を参照してください。provider のアカウントは Settings ではなく、ヘッダーの **Accounts**
グループにあります。[CodingAgent Accounts](./coding-agent-accounts.md) を参照してください。

## Storage & retention

Kavor は、保存するデータの量を既定で制限します。このクリーンアップがなければ、古いメッセージ、移行バックアップ、
キャッシュは際限なく増えていきます。新しいプロファイルでは保持の制限が最初から有効になっており、各上限は
このページで変更できます。

### 各行が管理するもの

| 行 | 既定値 | 選択肢 |
| --- | --- | --- |
| **Messages between CodingAgents**（各メッセージの宛先を含む） | 180 日 | 30、90、180、365 日、または Forever |
| **Channel messages** | 180 日 | 30、90、180、365 日、または Forever |
| **Migration backups** | 最新の 3 件 | Last 1、Last 3、Last 5 |
| **Web Browser cache**（共有プロファイルの HTTP キャッシュとコードキャッシュ） | 1 GB | 256 MB、512 MB、1 GB、2 GB |
| **Kavor Code Cache and GPU caches** | 合計 512 MB | 256 MB、512 MB、1 GB |
| **Terminal recovery and history of deleted Nodes** | 次回のクリーンアップで削除 | 選択肢なし |
| **Crash reports** | 30 日 | 7、30、90 日 |

各上限の仕組みは次のとおりです。

- **メッセージの経過日数は作成時から数えます。** 上限より古い CodingAgents 間のメッセージは、その宛先とともに
  削除されます。
- **Channel messages** には、Channels の処理記録と Agent のトランスクリプトが含まれます。メッセージを削除すると、
  Agent への依頼、Agent の応答、添付ファイルの記録も一緒に削除されます。WhatsApp の添付ファイルが 7 日で期限切れに
  なる仕組みは変わりません。
- **Migration backups** は、Kavor がデータベースを移行する前に作成する `kavor.before-schema-v*` のコピーです。上限の
  範囲内で、最新のものが残ります。手動で作成したコピーなど、それ以外の `kavor.before-*` ファイルには一切手を
  触れません。
- **上限を超えたキャッシュは丸ごと空にします。** 古いエントリーだけを削除することはできないためです。
- **Kavor Code Cache と GPU キャッシュ**は、Kavor の実行中は開いたままです。上限を超えた場合は、次回 Kavor の起動時に
  空にします。サイズが小さくなるのはこの再起動の後で、この行にはクリーンアップで解放された容量は表示されません。
- **削除した Terminal の残り**、つまり復旧データと履歴は、次回のクリーンアップで削除されます。

Kavor のデータベース内で解放された領域は、データベース自身が再利用します。そのため、このページには削除した
内容が表示されますが、データベースファイルのサイズは小さくなりません。

### 削除されないもの

- 配信が保留中、キューに入っている、またはまだ配信されていないメッセージ
- 未回答の質問など、完了していない Channel の会話
- 完了していない配信の応答履歴、または進行中の provider 切り替えで参照されているメッセージ（それが終わるまで）
- Web Browser の Cookie とサイトデータ
- まだ存在する Terminal の復旧データと履歴
- Kavor が復元中、または移行元として使用中のバックアップ

ページのフッターに、この一覧の要約が表示されます。

### 古いメッセージがすでに削除されている場合

新しいメッセージが、保持の制限ですでに削除されたメッセージへの返信であることがあります。新しいメッセージは
残り、応答履歴の中で古いメッセージがあった場所には **Earlier message removed by retention** と表示されます。
セッションやメッセージの読み取りは引き続き機能します。

削除されたメッセージに直接返信しようとすると、そのメッセージはもう存在しないというエラーで失敗し、何も
送信されません。これは CodingAgents 間のメッセージにも Channel messages にも当てはまります。

### クリーンアップが実行されるタイミング

最初のクリーンアップは Kavor の起動から 10 分後に実行され、以降は 24 時間ごとに実行されます。クリーンアップは
バックグラウンドで動き、インターフェースを止めることも、メッセージの配信を遅らせることもありません。

変更した上限は、次回のクリーンアップから適用されます。それまで、その行には **Applies at the next cleanup** と
表示されます。上限を変更しても確認は求められません。その時点では何も削除されないためです。

### 今すぐクリーンアップする

1. **Settings → Storage & retention** を開きます。
2. **Clean up now** をクリックします。

クリーンアップの実行中、ボタンは無効になり **Cleaning up…** と表示されます。完了すると、ページ上部に
"Last cleanup: today 09:12 · freed 412 MB" のような表示が出ます。表では各行のサイズが更新され、その下に、その行で
解放された容量が "−120 MB last cleanup" のように表示されます。

最初のクリーンアップ前は、ページ上部に **No cleanup yet** と表示されます。測定中のサイズは "—"、読み取れない
サイズは **Unavailable** と表示されます。

### クリーンアップが失敗した場合

ページ上部に **Last cleanup failed** と理由が表示されます。データは元のまま残ります。クリーンアップが、メッセージと
その宛先の一部だけを削除することはありません。ある行で失敗しても、他の行のクリーンアップは妨げられません。

## 制限

- 保持の制限は、Claude Code や Codex など、provider の CLI が持つネイティブのトランスクリプトを削除しません。
- Cookie とサイトデータが削除されるのは、**Web Browser** の **Browser data** を使ったときだけです。
- クリーンアップ後も Kavor のデータベースファイルは小さくなりません。領域は内部で再利用されます。
