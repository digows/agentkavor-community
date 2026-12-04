---
id: provider-handoff
title: "別のプロバイダーで作業を続ける"
description: "Handoff で同じ CodingAgent のプロバイダーを切り替え、作業の文脈が引き継がれたかを確認します。"
kind: guide
lastReviewedAt: 2026-12-03
canonicalUrl: https://agentkavor.com/ja/docs/provider-handoff
---

# 別のプロバイダーで作業を続ける

始めた作業を別の AI コーディングツールで続けたいときは、**Handoff** を使えます。Kavor は同じ CodingAgent のツールを切り替え、Canvas 上の位置と Connection を維持します。

**プロバイダー**は、CodingAgent を実行する AI ツールです。この手順は Kavor が対応するプロバイダーで使えます。ここでは Claude Code から Codex に切り替え、もう 1 つの CodingAgent にレビューを任せます。

## 始める前に

- 切り替え元と切り替え先のプロバイダーを同じコンピューターにインストールし、ログインしておきます。この例には Claude Code と Codex を使います。ヘッダーのアカウントパネルで利用できるかを確認できます。
- 練習用のプロジェクトを含む Workspace を開きます。同じ Canvas に、切り替え元のプロバイダーで実装する CodingAgent を用意します。レビューも試す場合は、別の CodingAgent に **Code Reviewer** の **Role** を設定します。Role は CodingAgent に与える指示の土台となる役割です。
- 実装担当の CodingAgent を **Relaunch** で起動します。切り替え先が参照できる会話を残すため、切り替え元で少なくとも 1 ターン実行します。

### このプロンプトをコピーする

`README.md` を作成または編集できる練習用 Workspace を使い、Claude Code の CodingAgent に貼り付けます。

```prompt
README.md に「テスト方法」セクションを追加してください。変更するファイルは README.md に限ります。このターンではプロジェクトの中身を確認し、見つかったテストコマンドを教えてください。見つからなければ、その旨を伝えてください。編集する前に私の確認を待ってください。
```

**期待する結果**は、Claude Code がテストコマンドか、見つからなかったことを返し、ファイルはまだ変更されていない状態です。この返答と README だけを変更するという条件を、切り替え後の確認に使います。

## 手動でプロバイダーを切り替える

次に使うツールが決まっている場合は、プロバイダーの表示行から切り替えます。

1. 作業中の CodingAgent で、名前のすぐ下にあるプロバイダーの表示行をクリックします。コントロールの名前は **Continue with another provider** です。
2. **Codex** など、切り替え先を選びます。切り替え内容を読み、表示されていれば **Model**、**Permission**、**Account** を確認します。切り替え先が **Needs setup** の場合は、表示された理由に応じてインストールやログインを済ませます。
3. **Switch to** に切り替え先の名前が付いたボタンをクリックします。この例では **Switch to Codex** です。ターンが進行中なら、Kavor は終了を待ちます。CodingAgent が待機中なら、切り替えはすぐに始まります。
4. 同じ Node の表示行が切り替え先に変わり、Connection が残っていることを確認します。その CodingAgent が初めて使うプロバイダーでは、切り替え先が独自のセッションを開き、切り替え元が保存した会話を参照できます。元のネイティブセッションは切り替え元に残ります。切り替え先を起動できなかった場合は、Node に表示されたメッセージと、実際に使用中のプロバイダーを確認します。

![同じ CodingAgent のヘッダーに Codex が表示され、Connection と README の変更範囲を確認する応答が見えます。](https://media.agentkavor.com/releases/3.0.0/guides/switch-coding-agent-provider/poster.54ce5f268e13.png)

*同じ CodingAgent を Claude Code から Codex に切り替え、切り替え前に決めた作業範囲を確認します。*

[プロバイダーの切り替えと作業の引き継ぎを見る](https://agentkavor.com/ja/videos/switch-coding-agent-provider)

## 作業の文脈が引き継がれたかを確認する

ヘッダーに新しいツールが表示されれば、切り替えを確認できます。作業の内容も引き継がれたかを確かめるには、次の操作を許可する前に、同じ CodingAgent に要約を求めます。この例では Codex のセッションが準備できたら、次の内容を貼り付けます。

```prompt
編集する前に、前の会話で合意した制約と次の作業を要約してください。私の確認を待ってください。
```

**期待する結果**は、Codex が作業対象は `README.md` に限られると答え、残りの作業を説明することです。その条件が回答に含まれなければ、編集を許可する前に伝え直してください。その CodingAgent が以前使ったプロバイダーに手動で戻すと、Kavor はそのプロバイダーの以前のセッションを再開し、前回の切り替え後のやり取りを参照できるようにします。

## Kavor が自動で切り替える条件

利用枠を使い切った場合、Kavor はターンの終了時に代替先を探すことがあります。まず優先されるのは、**同じプロバイダー**で別のログインを使うアカウントのローテーションです。自動 Handoff は**プロバイダー**の切り替えで、現在のプロバイダーで利用対象のアカウントすべての利用枠が尽きたと確認できたときに試みます。固定アカウントを使っている場合や、残りの利用枠が判定できない場合、利用枠が残っている場合は、現在のプロバイダーのままになることがあります。

1. プロバイダーの表示行のメニューで、この CodingAgent の **Automatic provider handoff** を確認します。
2. **Workspace providers** を使う場合は、ヘッダーの各プロバイダーのアカウントパネルを開き、切り替え元と少なくとも 1 つの切り替え先で **Provider Auto Handoff** をオンにします。これらの設定は初期状態ではオフです。独自の一覧を使う場合は、**Change in Settings** から **Collaboration** を開き、**This CodingAgent's list** を選びます。一覧で切り替え元と許可する切り替え先にチェックを付けます。
3. 切り替え先はインストール済みで、ログイン済みかつ利用枠が残っている必要があります。Role が設定されている場合、自動切り替え先は、その CodingAgent がまだ使ったことのないプロバイダーに限られます。Kavor が対象アカウントでモデルと推論レベルの組み合わせを使えると確認する必要もあります。組み合わせを利用できないと確認した場合、代わりの設定を選ぶよう求めることがあります。

同じ Node の表示が別のプロバイダーに変わったら、自動切り替えが行われたと分かります。条件を満たす切り替え先がなければ、現在のプロバイダーを使い続けます。

![Collaboration 設定で Automatic provider handoff がオンになり、Workspace providers と This CodingAgent's list の選択肢が表示されています。](https://media.agentkavor.com/releases/3.0.0/guides/automatic-handoff-settings/image.855559f043a9.png)

*Collaboration で、自動切り替えに使うプロバイダーの一覧を選びます。*

[同じプロバイダー内のアカウントとローテーションの仕組み](./coding-agent-accounts.md)を参照してください。[CodingAgent の操作方法](./coding-agent.md)も確認できます。
