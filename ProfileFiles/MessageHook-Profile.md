
## 目次
|API|機能概要|
|:--|:--|
|[Message Hook Get Channel API](#message_hook_get_channel)|チャンネル一覧を取得する。|
|[Message Hook Send Message API](#message_hook_send_meessage)|メッセージを投稿する。|
|[Message Hook Received Message API](#message_hook_received_meessage)|投稿されたメッセージを受信する。|
|[Message Hook Get Message API](#message_hook_get_meessage)|直近に投稿されたメッセージを取得する。|


## 機能概要
メッセージ送受信の機能を提供するAPI。

## <a name="message_hook_get_channel">Message Hook Get Channel API</a>
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Get Channel API|2.0.0|同期I/F|

### 概要
チャンネル一覧を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|messageHook|
|Extra|取得対象属性|attribute|String|-|channel|

### レスポンス
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="3" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.RESPONSE</td>
  </tr>

  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="3" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>セッションID</td>
    <td colspan="3" text-align="center">requestCode</td>
    <td>int</td>
    <td>-</td>
    <td>リクエスト/レスポンスセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>処理結果</td>
    <td colspan="3" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">channels</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>チャンネルデータ(Bundle)の配列</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td colspan="2">id</td>
    <td>String</td>
    <td>-</td>
    <td>チャンネルを識別するID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">name</td>
    <td>String</td>
    <td>-</td>
    <td>チャンネルの名前</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">type</td>
    <td>String</td>
    <td>-</td>
    <td>チャンネルのタイプ<br>・facebook<br>・line<br>・slack<br>など</td>
  </tr>
</table>

## <a name="message_hook_send_meessage">Message Hook Send Message API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Send Message API|2.0.0|同期I/F|

### 概要
メッセージを投稿する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|messageHook|
|Extra|取得対象属性|attribute|String|-|message|
|Extra|テキスト|text|String|○|送信する文言。<br>リソースURIが指定されていない時は省略できない。|
|Extra|リソースURI|resource|String|○|画像、音声、映像などのリソースへのURI。<br>テキストが指定されていない時は省略できない。|
|Extra|マイムタイプ|mimeType|String|○|送信するリソースのタイプ。<br>リソースURIが指定されている時は省略できない。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="message_hook_received_meessage">Message Hook Received Message API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Received Message API|2.0.0|非同期I/F(イベントI/F)|

### 概要
メッセージを受信する。

### メッセージ
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="2" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="2" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="2" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>messageHook</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>message</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">message</td>
    <td>Bundle</td>
    <td>-</td>
    <td>メッセージデータ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="9"></td>
    <td>messagerType</td>
    <td>String</td>
    <td>-</td>
    <td>メッセンジャーのタイプ<br>・facebook<br>・line<br>・slack<br>など</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>from</td>
    <td>String</td>
    <td>-</td>
    <td>送信元ID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>channelId</td>
    <td>String</td>
    <td>-</td>
    <td>チャンネルを識別するID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>timeStampe</td>
    <td>long</td>
    <td>-</td>
    <td>投稿した時間</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>text</td>
    <td>String</td>
    <td>○</td>
    <td>送られてきたメッセージのテキスト。<br>リソースURIが指定されていない時は省略されない。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>resource</td>
    <td>String</td>
    <td>○</td>
    <td>送られてきたメッセージのリソースへのURI。<br>メッセージが指定されていない時は省略されない。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>mimeType</td>
    <td>String</td>
    <td>○</td>
    <td>リソースのタイプ。<br>メッセージが指定されていない時は省略されない。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>messageType</td>
    <td>String</td>
    <td>○</td>
    <td>normal, direct, mention の文字列（複数になる場合がある”direct, mention”など）<br>
・normal: 通常メッセージ<br>
・direct: ダイレクトメッセージ<br>
・mention: メンション付きメッセージ<br>
＃メンション付きのメッセージのtextはメンション部分が削除されます。</td>
  </tr>
</table>



##  <a name="message_hook_get_meessage">Message Hook Get Message API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Message Hook Get Message API|2.0.0|同期I/F|

### 概要
直近に受信したメッセージの一覧を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|messageHook|
|Extra|取得対象属性|attribute|String|-|message|

### レスポンス
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="2" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.RESPONSE</td>
  </tr>

  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="2" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>セッションID</td>
    <td colspan="2" text-align="center">requestCode</td>
    <td>int</td>
    <td>-</td>
    <td>リクエスト/レスポンスセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="9"></td>
    <td>messagerType</td>
    <td>String</td>
    <td>-</td>
    <td>メッセンジャーのタイプ<br>・facebook<br>・line<br>・slack<br>など</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>from</td>
    <td>String</td>
    <td>-</td>
    <td>送信元ID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>channelId</td>
    <td>String</td>
    <td>-</td>
    <td>チャンネルを識別するID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>timeStampe</td>
    <td>long</td>
    <td>-</td>
    <td>投稿した時間</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>text</td>
    <td>String</td>
    <td>○</td>
    <td>送られてきたメッセージのテキスト。<br>リソースURIが指定されていない時は省略されない。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>resource</td>
    <td>String</td>
    <td>○</td>
    <td>送られてきたメッセージのリソースへのURI。<br>メッセージが指定されていない時は省略されない。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>mimeType</td>
    <td>String</td>
    <td>○</td>
    <td>リソースのタイプ。<br>メッセージが指定されていない時は省略されない。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>messageType</td>
    <td>String</td>
    <td>○</td>
    <td>normal, direct, mention の文字列（複数になる場合がある”direct, mention”など）<br>
・normal: 通常メッセージ<br>
・direct: ダイレクトメッセージ<br>
・mention: メンション付きメッセージ<br>
＃メンション付きのメッセージのtextはメンション部分が削除されます。</td>
  </tr>
</table>  