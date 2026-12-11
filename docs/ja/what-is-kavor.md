---
id: what-is-kavor
title: Kavor とは？
description: Coding Agent と永続的なエンジニアリングコンテキストを調整する、Kavor のローカルファーストな視覚システムを理解します。
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/ja/docs/what-is-kavor
---

# Kavor とは？

Kavor は、Coding Agent とその周囲のエンジニアリング作業を調整するローカルファーストな視覚システム
です。互いに無関係なチャットやターミナルに埋もれさせず、コンテキストを Canvas 上で見える状態に
保ちます。

Coding Agent は実装を安価にしました。しかし、問題を定義し、コンテキストを保ち、証拠をレビューし、
意思決定を行い、誰が何に対して行動できるかを理解する必要性はなくなっていません。Kavor はその作業に
明示的な構造を与えます。

## Kavor の仕組み

Workspace はあなたが選んだディレクトリを起点にします。Canvas には、Specifications、Files、Sticky Notes、
Terminals、WebBrowsers、Triggers、CodingAgents など、作業のリソースと参加者を表す Nodes を追加します。
Connections は到達可能な component を形成します。CodingAgent は直接の Connection がなくても、自分の
component 内の任意の Node と作業できます。設定やより強い境界が必要な場合、parameters と Guardrails は
特定の Connections に結び付いたままです。

1 つの CodingAgent が Specification を実装し、別の Agent が結果をレビューし、さらに別の Agent がリリースを
準備できます。個々の Agent セッションが終わっても、Specification と証拠は Workspace に残ります。グラフを
確認し、介入し、何を受け入れるかを決められます。

[![CodingAgents、Specifications、Files、Sticky Notes、Terminals が接続された Kavor Canvas](https://media.agentkavor.com/demos/canvas-overview/workspace.8f917eaa5261.jpg)](https://agentkavor.com/ja/videos/overview)

[実際の Kavor Workspace を 38 秒で見る →](https://agentkavor.com/ja/videos/overview)

## 中心的な用語

- **Workspace** — あなたが選んだディレクトリをルートとする Kavor 環境。
- **Canvas** — 作業を整理する視覚的な面。
- **Node** — CodingAgent、Specification、Sticky Note、Terminal、File、WebBrowser、Trigger など、Canvas 上の第一級項目。
- **Connection** — Nodes を到達可能な component に統合する、明示的で方向を持たない関係。
- **CodingAgent** — Workspace の参加者として動作する Agent プロバイダー。
- **Specification** — 意図、制約、受け入れ基準を記録する永続的な Markdown 契約。
- **Guardrail** — ユーザーが所有し、Connection に適用する制限。
- **Sticky Note** — 意思決定、観察、次の手順を共有するための非公式な作業メモリ。
- **WebBrowser** — 人と CodingAgent が同じライブ状態で観察し操作できる、実際の Chromium ページ。
- **Trigger** — アクティビティを起こす可視化された原因。Schedule は時間ベースのアクションに使えるソースです。

## Web もグラフに参加する

WebBrowser は実際のページを Canvas 上に保持します。CodingAgent と接続すると、人と Agent が同じタブ、
ナビゲーション、可視状態で作業でき、Web を会話に貼り付けたテキストへ縮小せずに済みます。Workspace を
切り替えてもページを生かしたままにでき、戻ったときに同じ状態を表示できます。

[![同じページを操作する CodingAgent に接続された Kavor WebBrowser](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)](https://agentkavor.com/ja/videos/web-browser-node)

[WebBrowser の動作を見る →](https://agentkavor.com/ja/videos/web-browser-node)

## ローカルに残るもの

Kavor はローカルファーストです。Workspace、リポジトリ、ファイル、ターミナル、プロバイダーセッションは、
あなたのマシン上であなたの管理下に残ります。Connection は Kavor 内の権限を表すものであり、Workspace の
非公開コンテンツを公開サービスへコピーする理由にはなりません。

Local-first は情報が一切外に出ないという意味ではありません。harnesses は設定したサービスを使います。Channels のメッセージは Channel のサービスを、添付ファイルは Kavor 管理の一時ストレージを使います。共有前に内容を確認してください。

## Agent Kavor と Channels

Canvas が仕事を整理し、**Agent Kavor** は **Channels** から CodingAgents との会話を続けられるようにします。最初は WhatsApp です。個人の会話で Workspace と agent を選ぶか、プロジェクト専用グループから依頼、質問への回答、結果の受け取りができます。

仕事は desktop に残り、Kavor は起動・サインイン・接続状態を保つ必要があります。Channel は Node や Connection ではなく、agent の権限も広げません。

[WhatsApp で Agent Kavor を設定する →](./agent-kavor.md)

## 最初の実用的なループ

小さく始めます。1 つの Specification を 1 つの CodingAgent と 1 つの Terminal に接続してください。
CodingAgent に契約を実装させ、証拠を確認し、意思決定を Workspace に残します。レビュー担当や複雑なループは、
作業に価値がある場合にだけ追加します。

[最初のループの完全なチュートリアル](./first-loop.md)に沿って、実装、レビュー、共有された証拠、
人間の判断を追加してください。

CodingAgent 自身に構造づくりを手伝わせたい場合は、[CodingAgents が Canvas を見て構築する仕組み](./coding-agents-and-canvas.md)
を参照してください。時間を起点に作業を始めるには [Schedule](./schedule.md) を学んでください。

すぐ使える依頼から始めますか？[最初のループの prompt をコピー](./first-loop.md#codingagent-と一緒に組み立てますか)し、タスクに合わせて調整して、準備と期待する結果を確認してから CodingAgent に送ってください。

## 1 つのアプリケーション、複数の Workspaces

異なる Workspaces を独立したウィンドウで開き、複数のモニターへ配置できます。各ウィンドウは独自の Canvas と
セッションを保持しながら、アプリケーションは 1 つの共有 runtime を使い続けます。

![異なるウィンドウで開かれた複数の Kavor Workspaces](https://media.agentkavor.com/releases/1.3.0/multiple-workspaces/overview.baa20506a993.jpg)

[Kavor をダウンロード](https://download.agentkavor.com/ja)するか、[リリースノート](./release-notes/index.md)をお読みください。

## Workspace を複製する

**Clone Workspace** は Workspace の複製を別のフォルダに作ります。元の Workspace は変更されません。ヘッダーの Workspaces パネルから開きます。各 Workspace の行には、Open in a new window、Archive、Delete と並んで **Clone Workspace** の操作があります。

ダイアログでは名前と **Destination folder**（保存先フォルダ）を指定します。名前は元の名前に "copy" を付けた値で始まります。保存先には、どの Workspace も使っていない既存のフォルダを選びます。保存先は元の Workspace のフォルダの内側にも、そのフォルダを含むものにもできません。Kavor はフォルダの下にその旨を表示し、別のフォルダを選ぶまで Clone を無効のままにします。

次に **What to copy**（コピーする内容）を選びます。ダイアログを開くと、すべてのオプションがオンになっています。不要なものはオフにするか、**Clear all**（すべて解除）を使ってください。

- **CodingAgents**: 各 CodingAgent を、その provider、Role、アカウント、Git の選択、設定とともにコピーします。複製では新しいセッションを開始します。
- **Terminals**: 各 Terminal を設定とともにコピーします。新しいシェルを開始します。
- **Web Browsers**: 各 Web Browser を、開いているタブのアドレスとともにコピーします。ブラウザのデータはコピーされません。複製の Web Browsers は、Kavor のすべての Web Browser とログインを共有します。
- **Sticky Notes**: 各 Sticky Note を内容とともにコピーします。
- **Triggers**: 各 Trigger を、スケジュールと対象とともにコピーします。複製では常に**一時停止**の状態になります。複製で手動で再開してください。
- **Specifications and files**（仕様とファイル）: 各 Specification、File、Diagram、Text Document Node を、保存先の同じパスにあるファイルとともにコピーします。
- **Workspace settings**（Workspace の設定）: アカウント設定、Handoff の設定、ドキュメントのルート、図のフォルダをコピーします。

Connection は、両端の Node がどちらもコピーされたときにコピーされます。コピーされない Node への Connection は省かれ、ダイアログにその旨が表示されます。独自の worktree で作業していた CodingAgent は、保存先にある同じリポジトリの共有フォルダにコピーされます。

**コピーされないもの:** CodingAgent の会話、メッセージ、provider のセッション、Specification の出力。Terminal の出力。ブラウザのデータ（複製の Web Browsers は、Kavor のすべての Web Browser と共有するログインを使います）。Trigger の実行履歴。Workspace の WhatsApp グループ。複製は別の Workspace なので、**Channels** で複製用のグループを設定してください。

複製する前に、次の 2 点を確認してください。

- 複製が書き込むパスに、保存先のファイルがすでにある場合、ダイアログはそのパスを一覧表示し、確認ボタンには **Clone and overwrite N files**（N 個のファイルを複製して上書き）と表示されます。上書きされるファイルは置き換えられます。
- ファイルが Workspace のフォルダの外にある Specification、File、Diagram、Text Document Node は複製できません。ダイアログはその Node を示します。その Node を除いて複製するには **Specifications and files** をオフにしてください。

複製は全部成功するか、まったく行われないかのどちらかです。失敗した場合、Kavor は上書きしたファイルも含め、書き込んだものをすべて元に戻し、元の Workspace は変更されません。完了すると、ウィンドウは複製に切り替わり、通知が表示されます。何も自動的には開始されません。
