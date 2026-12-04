---
id: reuse-team
title: "Team を追加して構成を保存する"
description: "Team のテンプレートを Canvas に追加し、選んだ構成を別の Workspace で再利用します。"
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/ja/docs/reuse-team
---

# Team を追加して構成を保存する

プロジェクトごとに同じ実装担当とレビュー担当を用意するなら、毎回ゼロから追加してつなぐ必要はありません。Kavor ではカタログから **Team** を追加し、自分で選んだ構成も再利用のために保存できます。

**Team** は、再利用できる **Node** と **Connection** の組み合わせです。Node は CodingAgent や Sticky Note など、Canvas 上の要素です。Connection はそれらの要素をつなぎます。Team には、役割を表す **Role** が設定済みの CodingAgent を含められます。

ここでは実装担当とレビュー担当がいるテンプレートを追加し、その一部を別の Workspace で使えるように保存します。

## 始める前に

Kavor にサインインし、Canvas に空き領域のある練習用の Workspace を開きます。ライブラリに保存するにはインターネット接続が必要です。Claude Code や Codex などのプロバイダーは、使用する CodingAgent を起動する段階でインストールとログインが必要になります。

## テンプレートから Team を追加する

テンプレートを使うときは、Canvas に追加する前に詳細を開き、含まれている役割を確認します。

1. **Roles & Teams** を開き、**Teams** タブを選びます。
2. **Build & Review Team** を開きます。カタログに表示されない場合は、別のテンプレートを選んで説明に記載された CodingAgent を確認してください。この例の 2 つの役割をそろえるには、**Full-Stack Engineer** と **Code Reviewer** を探します。
3. 詳細画面で **Add to Canvas** をクリックします。Kavor は Node と Connection をまとめて追加し、選択状態で Canvas に表示します。CodingAgent にはテンプレートの Role が設定され、**停止した状態**で追加されます。使うときは、求められた場合にプロバイダーを選び、その Node で **Relaunch** をクリックします。

![Add to Canvas を押すと、チームの Node と Connection が追加され、CodingAgent は停止したままです。](https://media.agentkavor.com/releases/3.0.0/guides/add-team/animation.b387736b3200.gif)

*Add to Canvas でチームの構成を追加します。各 CodingAgent を起動するタイミングは自分で決められます。*

## 選んだ構成を保存して再利用する

実装とレビューの 2 つだけを使い回したいときや、プロジェクトに合わせて構成を調整したときは、必要な Node を選んで保存します。

1. Canvas の空き領域からドラッグし、2 つの CodingAgent の Node を選びます。作業の目的を書いた Sticky Note も保存したければ、選択範囲に含めます。Connection を残すには、つながっている両方の Node を選びます。
2. Canvas の選択範囲内で右クリックし、**Create Team from selection…** を選びます。
3. **Name** に `実装とレビュー`、**Category** に `開発` と入力します。プレビューと **Nodes**、**Connections** の一覧を見て、除外された項目も確認します。確認中に選択範囲が変わり、**Refresh review** が表示されたらクリックします。
4. **Create Team** をクリックします。**Roles & Teams → Teams → Yours** で **実装とレビュー** を探します。別の Workspace でこの Team を開き、**Add to Canvas** を使うと、保存した構成を再利用できることを確認できます。

![Yours に保存された実装とレビューの Team が開いており、新しい Workspace に同じ Node の構成が表示されています。](https://media.agentkavor.com/releases/3.0.0/guides/save-reuse-team/poster.3d3685a8aee2.png)

*Canvas で選んだ構成を Yours に保存し、別の Workspace で再利用します。*

[Team を保存して再利用する動画を見る](https://agentkavor.com/ja/videos/save-reuse-team)

Team に保存されるのは、確認した構成です。Role、選んだ Connection の Guardrail、選んだ Sticky Note の全文が含まれます。セッション、認証情報、会話は含まれません。Sticky Note をアカウントにひもづくライブラリへ保存する前に、内容を確認してください。Team を追加するたびに、独立した構成が Canvas に作られます。

[CodingAgent の担当を決める方法を見る](./agents-and-roles.md)。
