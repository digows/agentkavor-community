---
id: web-browser
title: "WebBrowser：agentの前で開発してテストする"
description: Kavorの共有WebBrowserでWebアプリを開発し、bugを再現し、ページをdebugし、E2Eフローを証明します。
kind: guide
lastReviewedAt: 2026-10-29
canonicalUrl: https://agentkavor.com/ja/docs/web-browser
---

# WebBrowserは人とagentの前にアプリを置きます

WebBrowserはCanvas内のライブChromium surfaceです。接続されたCodingAgentは、人が見ている同じページを観察、
操作、待機、debug、testできます。

このガイドを読みながら、別タブで[KavorのWebBrowserデモ](https://agentkavor.com/ja/videos/web-browser-node)を
確認できます。

![人と同じページを共有するWebBrowserに接続したCodingAgent](https://media.agentkavor.com/releases/1.6.0/web-browser/poster.05d724ba99c7.png)

## 開発ツールとしてのbrowser

Webアプリ開発では、CodingAgentはファイル編集だけでなく、アプリを開き、操作し、実際の状態を待ち、browserで
起きたことを調査する必要があります。

CodingAgent + WebBrowser Connectionにより、Kavorが仲介する幅広い操作を利用できます。

- **観察：** ページ状態、accessibility snapshot、screenshot
- **操作：** click、field入力、text挿入、key press、選択、check、scroll、drag、file upload、dialog応答
- **同期：** selector、text、URL、load state、network idle、指定条件の待機
- **debug：** console message、network request、保持されたresponse body
- **test：** bug再現、E2E flow、視覚的な証拠の保存
- **scenario分離：** 管理されたtest中のnetwork responseのblock、continue、fulfill
- **ページ管理：** tabのopen、select、close、download追跡、authentication challenge

目的はbrowserを自動化の裏に隠すことではなく、agentが作業する状態と操作を検証可能にすることです。

## Webアプリの実用的なループ

WebBrowserとCodingAgentを同じcomponentに置きます。アプリがローカルで動くなら、serverを起動するTerminalも
接続します。

agentには、操作前の観察、失敗する経路の再現、console・network・screenshotの証拠収集、定義されたスコープ内の
コード変更、新しい状態を待った再検証を依頼します。結果と残るリスクは[Sticky Note](./sticky-note.md)に記録します。

開始promptの例です。

到達可能な WebBrowser でアプリケーションを開いてください。URL と期待する動作を示し、実装範囲は先に Specification で定めます。

```prompt
接続されたアプリをWebBrowserで開いてください。最初にコードを変更せずページを観察してフローを再現し、原因候補と最小変更を説明してから、視覚情報とconsoleの証拠で全経路を検証してください。
```

**期待する結果:** agent は変更を決めつけず、再現と証拠から始めます。認証不足や人の操作が必要な場合は報告する必要があります。

## 証拠に基づいて開発する三つの例

### フォームのbugを再現する

Terminalでサーバーを動かし、WebBrowserでアプリを開いて依頼します：

管理下のアプリケーションでテストデータを使い、サーバーと WebBrowser を用意してください。コード修正は別途許可します。

```prompt
不正なメールアドレスと有効なアドレスで送信を再現してください。コードを編集する前に、欄の状態、
表示されたメッセージ、requestの有無を記録してください。許可された修正後に両経路を繰り返し、ページを
再読み込みせずアドレスを直す経路も検証してください。
```

**期待する結果:** 成功メッセージだけでなく、画面上の状態と観察したネットワーク動作から、無効、有効、回復の経路を比較します。

期待するのは表示された動作と観察したrequestsです。メッセージのscreenshotだけでは送信が止まったと
証明できません。networkで基準を確認します。

### ページが空になった理由を調べる

到達可能な WebBrowser で対象ページを開いたままにしてください。今回の診断ではコード変更を許可せず、CodingAgent に貼り付けます。

```prompt
ページを観察し、consoleのエラーと欠けた内容に関連するrequestを確認してください。networkの失敗、
想定外の応答、renderingのエラーを区別し、関連URL、status、利用できる証拠を記録してください。
応答本文を観察できない場合は、その制限を示してください。
```

**期待する結果:** 保持された情報を使ってネットワーク、応答、描画の問題を分けます。破棄済みまたは取得できない内容は制限として示します。

コードを変更する前に原因を区別できる手掛かりを得ることが期待する結果です。内容がないだけではbackendの
故障と断定できません。

### networkの失敗から回復できるか検証する

あなたが管理するテストアプリで一時的なシナリオを依頼します：

管理下のアプリケーションとテスト環境だけで使ってください。Specification で対象リクエストと想定する失敗時の動作を定めます。

```prompt
Specificationで定義した読み込みrequestだけにエラー応答をシミュレートしてください。失敗メッセージと
再試行を確認し、その後一時ルールを削除して通常の経路が回復することを確認してください。結果を残し、
networkルールを解除してテストを終えてください。
```

**期待する結果:** テストは失敗と回復を記録し、一時ルールを削除します。無関係なリクエストにシミュレーションを適用しないでください。

隔離したシナリオで失敗と回復を確認します。テスト用のendpointsとデータを使い、関係ないrequestsを変更しない
十分に具体的なシミュレーションにしてください。

## 人も使う同じbrowser

WebBrowserはWorkspace内の通常ページとしても使えます。documentを開き、videoを見て、agentsが働く間に参考ページ
を残せます。

YouTubeなど一般的なページは自然な用途です。Netflixなどのstreaming serviceはauthentication、DRM、permission、
system条件を必要とする場合があるため、Kavorは特定serviceでの再生を保証しません。

## 見えないbrowserではなく共有surface

agentと人は同じライブページを共有します。人は操作を見て介入できます。agentに隠れたprivate windowはありません。
永続tabはKavor専用browser profileに属し、WebBrowsers間で共有されます。外部Chromeのextension、history、cookieは
自動的に再利用されません。

ページ内容は信頼できないdataです。WebBrowserはremote browser serviceでも、machine filesystemへの一般権限でも
ありません。

### ダウンロードは WebBrowser の中に残る

ページがダウンロードしたファイルは、保存ダイアログを出さずに Downloads フォルダーへ保存されます。ダウンロードは Node の下部の
バーに、ファイル名と進捗とともに表示されます。実行中は **Cancel**、完了すると **Open** と **Show in folder** が表示されます。
agent が開始したダウンロードも同じバーを使います。ファイルがアプリやスクリプトの場合、Kavor は開く前に確認します。
ファイルが既存のファイルを上書きすることはありません。新しいコピーには `report (1).pdf` のように番号が付きます。

各ファイルの保存先を尋ねられるようにするには、**Settings → Web Browser → Downloads** で **Ask where to save each file**
を有効にします。既定では無効です。`alert` や `confirm` などのページのダイアログと、ファイル選択ダイアログは、引き続き通常の
システムウィンドウとして開きます。

### ポップアップは Node の横に開く

サインインや支払いのためのウィンドウを開くページには、新しいタブではなく Node に紐づいたポップアップウィンドウが開きます。
そのためページは、開いたウィンドウとのつながりを保てます。新しいページを開く通常のリンクは、引き続きタブになります。
ポップアップは Kavor のウィンドウより前面に残りますが、ほかのアプリより前面にはなりません。サイトがポップアップを閉じたとき、
**Close** をクリックしたとき、またはそのタブか Node を閉じたときに閉じます。Esc では閉じません。

Node のアドレス欄には **Popup open** と **Show** ボタンが表示されます。**Show** を押すとポップアップが前面に出ます。
タブにはポップアップの印が表示されます。ポップアップが開いているタブは休止しません。ポップアップからの権限の要求は、
ほかの要求と同じく、ポップアップ自身の中であなたに尋ねます。

## 制限と注意

### ライフサイクルと音声を制御する

Node の設定で **Shutdown** は実行中のページを閉じ、**Start** は Browser を再開します。保存済みタブやサインインなどのサイトデータは残りますが、未送信フォームやメモリ上だけの状態は失われる場合があります。停止は cookies の消去や Node の削除ではありません。

**Mute browser audio** はその Browser の全タブとポップアップを消音します。音声設定と明示的な開始・停止の意図は保存され、Workspace の切り替えや UI の再マウントで取り消されてはいけません。

活動中のページは可視 Canvas の外でも agent が利用できます。全ページやプロセスを常時動かす必要はありません。画面を離れるだけで終了すると考えず、セッションを終えるときは Shutdown を使ってください。

CAPTCHA、passkey、site permission、certificate、authentication promptは人の対応が必要な場合があります。
snapshot referenceはnavigationやDOM変更後に期限切れになるため、再取得します。network ruleは一時的で、test後に
消去します。開発profileはself-signed、expired、private authority certificateを受け入れるため、悪意あるnetworkに
対する保護が弱くなります。機密serviceへloginする前に注意してください。

snapshotはcross-origin frameを省略することがあり、consoleとnetwork historyには上限があります。agentは観察した
証拠を報告し、確認できなかった内容を作りません。

同じwindowでWorkspaceを切り替えても、Kavorは表示中のページを維持します。別のWorkspaceが見えている間も接続
CodingAgentはその状態を操作できます。tabを閉じる、Nodeを削除する、sessionを終了すると継続性は終わります。

### Site permissions

ページがカメラ、マイク、位置情報、通知、デバイスなどの権限を求めると、Kavor は Web Browser 内にプロンプトを表示します。あなたが許可するまで、権限は与えられません。例外は、ページがサニタイズ済みのテキストをクリップボードに書き込む場合だけです。USB、HID、シリアルポートなどのデバイスを含め、ほかのすべての要求で確認が求められます。回答できるのはあなただけです。CodingAgent はページを操作している最中でも、権限のプロンプトに回答できません。

Kavor は回答をサイトごとに記憶するため、許可したか拒否したかにかかわらず、そのサイトに再度尋ねることはありません。サイトとは origin、すなわちスキーム、ホスト、ポートの組です。`localhost:3000` と `localhost:5173` は別のサイトです。ページが別のサイトのフレームを埋め込んでいる場合、プロンプトには両方のサイトが表示され、回答はその組み合わせについて記憶されます。

記憶された回答を確認または取り消すには、**Settings → Web Browser** を開き、**Site permissions** を探します。回答を削除したあとに再び尋ねられるには、ページを再読み込みしてください。**Browser data** で Cookie とサイトデータを消去しても、記憶された権限は削除されません。権限が削除されるのは **Site permissions** からだけです。

あなたの回答がないまま終了した要求は記憶されません。たとえば、回答を待っている間にタブが休止すると、その要求は拒否されますが、その拒否は記憶されず、サイトは後で再び尋ねることがあります。このバージョンでは画面共有を利用できないため、ページは Web Browser 内であなたの画面を共有できません。

### バックグラウンドのページは休止する場合があります

ページの休止は既定で無効です。有効にするには、**Settings → Web Browser** を開き、**Hibernate background pages** を有効にして、時間を 1 h、2 h、4 h、8 h、24 h から選びます。有効にすると、2 h があらかじめ選択されています。この設定はすべての WebBrowsers に適用され、Node ごとのルールはありません。

選択した時間のあいだ、画面上の WebBrowser で表示中のタブにならず、どの agent にも操作されなかったタブは休止します。音声を再生中のタブ、ダウンロードが進行中のタブ、ダイアログが開いているタブは休止しません。

- **残るもの：** タブのアドレス、タイトル、アイコン、およびプロファイルの cookies とサイトデータ。
- **失われるもの：** フォームの入力内容やアクティブな接続などのページの状態と、agent がそのタブに設定したネットワークルール。戻る・進むの履歴は保証されません。まだ回答されていない権限の要求は拒否され、その拒否は記憶されません。

タブは、表示されたとき、または agent が操作したときにアドレスを再読み込みします。画面上では、ページが表示されるまでアドレスと **Reloading…** を表示します。ウィンドウが隠れているときなど、再読み込みを開始できない間は **Reloads when you open it** を表示します。agent の操作はページの読み込みを待ってから実行されます。agent がネットワークルールを必要としていた場合は、もう一度設定します。

## ConnectionとGuardrail

直接のCodingAgent + WebBrowser pairはbrowserをagentの到達可能componentに置きます。有効な経路でSpecification、
Files、Terminal、Sticky Note、他のCodingAgentsも同じグラフに参加できます。視覚的な近さやmessageの言及はaccessを
作りません。

WebBrowser専用Guardrailは現在ありません。同じグラフの別resourceの制限は維持されます。read-only Fileはread-only、
Terminalは自身のcontrolを保ち、Specificationはlifecycleに従います。

## 次に読む

- CodingAgent + WebBrowser contractの[Connections matrix](./connections.md)
- [CodingAgentsがCanvasを見て構築する方法](./coding-agents-and-canvas.md)
- browser、code、evidenceを[最初のループ](./first-loop.md)で組み合わせる
- test前に[Specification](./specification.md)で期待動作を定義する
