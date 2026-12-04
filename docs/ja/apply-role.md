---
id: apply-role
title: "CodingAgent に Role を割り当てる"
description: "CodingAgent に Role を割り当て、Canvas で指示と実行中のモデルを確認します。"
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/ja/docs/apply-role
---

# CodingAgent に Role を割り当てる

実装とレビューを別々の CodingAgent に任せるとき、会話のたびに担当を説明し直すのは手間です。Kavor では各 CodingAgent に **Role** を割り当て、適用された内容を Canvas で確認できます。

**Role** は、CodingAgent の作業を導く役割です。指示、モデルや推論レベルの設定、アイコンや色などの外観が含まれます。**プロバイダー**は、Claude Code や Codex のように CodingAgent を実行する AI ツールです。

ここでは、一方の CodingAgent が小さな変更を実装し、もう一方がその結果をレビューします。まず実装を担当する CodingAgent に **Full-Stack Engineer** を割り当てます。レビュー担当には同じ手順で **Code Reviewer** を割り当てられます。

## 始める前に

Kavor にサインインし、**Canvas** に CodingAgent が少なくとも 1 つある Workspace を開きます。Canvas は Node と Connection が並ぶ作業領域です。CodingAgent がまだなければ、ツールバーから追加し、**Claude Code** を選びます。セッションを試すには、プロバイダーをインストールしてログインしておきます。停止中の CodingAgent に Role を設定するだけなら、セッションは閉じたままでかまいません。

## 実装担当の Role を割り当てる

既定の指示を使っている CodingAgent には、作業を始める前に Node の選択画面から Role を設定できます。

1. 実装を担当する CodingAgent のヘッダーで **ROLE** タブを開きます。すでに Role がある場合は、**Change Role** をクリックして一覧を開きます。
2. **Full-Stack Engineer** を検索し、該当する項目を選びます。初めて割り当てるときは **Assign Full-Stack Engineer?** と表示されます。既存の Role を変更する場合は、新旧の名前が表示されます。
3. 適用後の動作を読み、**Confirm** をクリックします。CodingAgent が停止中なら、Kavor は次回起動に備えて Role を保存し、プロセスを停止したままにします。

[![CodingAgent の横に開いた ROLE タブに、Assign Full-Stack Engineer? と Confirm ボタンが表示されています。](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/detail.7c7d937b264b.png)](https://media.agentkavor.com/releases/3.0.0/guides/apply-role/full.848640761304.png)

*ROLE パネルでは、割り当てる役割と確定後の動作を確認できます。*

実行中に確定すると、プロセスはすぐに再起動し、進行中のターンは中断します。その作業を最後まで続けさせたい場合は、ターンが終わってから確定してください。プロバイダーとセッションによって、Kavor は既存のセッションを再開するか、前の会話を読める新しいセッションを開きます。たとえば、インストール済みの Claude Code が再開時に新しい Role を適用できる場合、会話は同じセッションで続きます。確定前にパネルの説明を確認し、変更がブロックされた場合は表示された理由を読んでから再試行してください。

## 指示と実行中のモデルを確認する

確定後は **ROLE** パネルで適用内容を確認できます。

- **ROLE** を開き直し、**Full-Stack Engineer**、Role のアイコン、指示を表示する **Prompt** を確認します。Node には Role の外観が適用されます。CodingAgent に自分で付けた名前はそのまま表示されます。
- **Role defaults** では、Role がプロバイダーごとに指定する設定を確認できます。**This CodingAgent** の **Requested** は要求した設定で、**Running** が表示されていれば、プロセスが実際に使っている設定が分かります。CodingAgent 固有の設定を指定したときや、プロバイダーが要求した設定を拒否したときに比較できます。
- 別の CodingAgent があれば **Code Reviewer** を割り当てます。Canvas 上で実装担当とレビュー担当が分かり、両者はそれぞれのプロセスとセッションを使い続けます。

[Canvas で担当を分ける方法を確認する](./agents-and-roles.md)。
