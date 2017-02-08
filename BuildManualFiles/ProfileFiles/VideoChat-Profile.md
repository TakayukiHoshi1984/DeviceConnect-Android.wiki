
## 目次
|API|機能概要|
|:--|:--|
|[VideoChat Get Profile API](#videochat_get_profile)|プロフィール情報を取得する。|
|[VideoChat Update Profile API](#videochat_update_profile)|プロフィール情報を更新する。|
|[VideoChat Get Address API](#videochat_get_address)|接続先のアドレス一覧を取得する。|
|[VideoChat Call API](#videochat_call)|VideoChatの接続を行う。|
|[VideoChat Stop Call API](#videochat_stop_call)|接続中のビデオチャットの切断を行う。|
|[VideoChat Incoming Event API](#videochat_incoming)|他デバイスからの着信イベントを受領する。|
|[VideoChat OnCall Event API](#videochat_oncall)|通話開始イベントを受領する。|
|[VideoChat Hangup Event API](#videochat_hangup)|切断イベントを受領する。|

## 機能概要
スマートデバイスが持つビデオチャット機能を提供する。

## 参考API
なし

## <a name="videochat_get_profile">VideoChat Get Profile API


|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Get Profile API|2.0.0|同期I/F|

### 概要
プロフィール情報を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|profile|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|デバイス名|name|string|-|デバイス自身の名前|
|Extra|アドレスID|addressId|string|-|デバイス自身のアドレスID|

## <a name="videochat_update_profile">VideoChat Update Profile API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Update Profile API|2.0.0|同期I/F|

### 概要
プロフィール情報を更新する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|profile|
|Extra|名前|name|String|-|新規にデバイスに付ける名前|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="videochat_get_address">VideoChat Get Address API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Get Address API|2.0.0|同期I/F|

### 概要
接続先のアドレス一覧を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|address|
|Extra|アドレスID|addressId|String|○|指定すると、接続先アドレスに対応する情報のみ取得できる。|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|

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
    <td>アドレス一覧</td>
    <td colspan="2" text-align="center">addresses</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>アドレスを格納する配列</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>デバイス名</td>
    <td rowspan=3></td>
    <td>address</td>
    <td>string</td>
    <td>-</td>
    <td>接続先のデバイス名</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>接続先のアドレスID</td>
    <td>addressId</td>
    <td>string</td>
    <td>-</td>
    <td>接続先のアドレス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>状態</td>
    <td>status</td>
    <td>string</td>
    <td>-</td>
    <td>デバイスの状態
        <ul>
            <li>idle: 待機状態</li>
            <li>calling: 発信状態</li>
            <li>talking: 通話状態</li>
        </ul>
    </td>
  </tr>
</table>


## <a name="videochat_call">VideoChat Call API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Call API|2.0.0|同期I/F|

### 概要
VideoChatの接続を行う。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|call|
|Extra|接続先アドレスID|addressId|String|-|接続先のアドレス|
|Extra|映像リソースURI|video|String|○|<ul><li>true: デバイス標準のカメラから取得できる映像を利用する。</li><li>false: 映像リソースを利用しない。</li><li>URI: 指定されたURIにある映像リソースを利用する。</li></ul>省略された場合は、trueと同じ扱い。|
|Extra|音声リソースURI|audio|String|○|<ul><li>true: デバイス標準のマイクから取得できる映像を利用する。</li><li>false: 音声リソースを利用しない。</li><li>URI: 指定されたURIにある音声リソースを利用する。</li></ul>省略された場合は、trueと同じ扱い。|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|
|Extra|出力設定|outputs|String|○|<ul><li>HOST表示: host</li><li>アプリケーション表示:app</li></ul>ホストデバイスの画面上に表示する場合はhostを指定する。省略された場合はhost指定として動作する。アプリケーション等でURIを参照して表示する場合は、appを指定する。|
|Extra|サンプリング周波数|audioSampleRate|int|○|<ul><li>48000</li><li>44100</li><li>32000</li><li>22050</li></ul>サンプリング周波数を設定する。省略された場合は48000。|
|Extra|量子化ビット数|audioBitDepth|String|○|<ul><li>PCM_8BIT</li><li>PCM_16BIT</li><li>PCM_FLOAT</li></ul>量子化ビット数を設定する。省略された場合はPCM_FLOAT。|
|Extra|チャンネル数|audioChannel|String|○|<ul><li>Monaural</li><li>Stereo</li></ul>チャンネル数を設定する。省略され場合は、Monaural。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="videochat_stop_call">VideoChat Stop Call API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Stop Call API|2.0.0|同期I/F|

### 概要
接続中のVideoChatの切断を行う。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|call|
|Extra|接続先のアドレスID|addressId|string|-|接続先のアドレス|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|


### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="videochat_incoming">VideoChat Incoming Event API


|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Incoming Event API|2.0.0|同期I/F|

### 概要
他デバイスからの着信イベントを受領する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|incoming|
|Extra|セッションキー|sessionKey|String|-|セッションキー|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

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
    <td>セッションキー</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>videochat</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>incoming</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">incoming</td>
    <td>Bundle</td>
    <td>-</td>
    <td>発信元デバイスの情報を格納したオブジェクト。(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan=3></td>
    <td>name</td>
    <td>String</td>
    <td>-</td>
    <td>発信元デバイスの名前。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>addressId</td>
    <td>String</td>
    <td>-</td>
    <td>発信元デバイスのアドレス。</td>
  </tr>
</table>

## <a name="videochat_oncall">VideoChat OnCall Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat OnCall Event API|2.0.0|同期I/F|

### 概要
通話開始イベントを受領する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|oncall|
|Extra|セッションキー|sessionKey|String|-|セッションキー|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

### メッセージ

<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="4" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="4" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="4" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="4" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="4" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="4" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>videochat</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="4" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>oncall</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="4" text-align="center">oncall</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>通話を開始したデバイスの情報の配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan=30></td>
    <td colspan=3>name</td>
    <td>String</td>
    <td>-</td>
    <td>発信元デバイスの名前。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan=3>addressId</td>
    <td>String</td>
    <td>-</td>
    <td>発信元デバイスのアドレス。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>相手局リソース情報</td>
    <td colspan=3>remote</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>相手局リソース情報</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>映像関連情報</td>
    <td rowspan=6></td>
    <td colspan=2>video</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>映像関連情報</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>映像リソースURI</td>
    <td rowspan=5></td>
    <td colspan=1>uri</td>
    <td>String</td>
    <td>○</td>
    <td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>String</td>
    <td>○</td>
    <td>映像リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>フレームレート</td>
    <td colspan=1>frameRate</td>
    <td>int</td>
    <td>○</td>
    <td>映像リソースのフレームレート。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>幅</td>
    <td colspan=1>width</td>
    <td>int</td>
    <td>○</td>
    <td>通知時点での幅（可変）</td>
  <tr>
    <td>Extra</td>
    <td>高さ</td>
    <td colspan=1>height</td>
    <td>int</td>
    <td>○</td>
    <td>通知時点での高さ（可変）</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>音声関連情報</td>
    <td rowspan=7></td>
    <td colspan=2>audio</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>音声関連情報</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>音声リソースURI</td>
    <td rowspan=6></td>
    <td colspan=1>uri</td>
    <td>String</td>
    <td>○</td>
    <td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>String</td>
    <td>○</td>
    <td>音声リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サンプルレート</td>
    <td colspan=1>sampleRate</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのサンプルレート。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>チャンネル数</td>
    <td colspan=1>channels</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのチャンネル数。</td>
  <tr>
    <td>Extra</td>
    <td>サンプルサイズ</td>
    <td colspan=1>sampleSize</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのサンプルサイズ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ブロックサイズ</td>
    <td colspan=1>blockSize</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのブロックサイズ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>自局リソース情報</td>
    <td colspan=3>local</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>自局リソース情報</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>映像関連情報</td>
    <td rowspan=6></td>
    <td colspan=2>video</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>映像関連情報</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>映像リソースURI</td>
    <td rowspan=5></td>
    <td colspan=1>uri</td>
    <td>String</td>
    <td>○</td>
    <td>映像のリソースURI。省略された場合は映像無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>String</td>
    <td>○</td>
    <td>映像リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>フレームレート</td>
    <td colspan=1>frameRate</td>
    <td>int</td>
    <td>○</td>
    <td>映像リソースのフレームレート。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>幅</td>
    <td colspan=1>width</td>
    <td>int</td>
    <td>○</td>
    <td>通知時点での幅（可変）</td>
  <tr>
    <td>Extra</td>
    <td>高さ</td>
    <td colspan=1>height</td>
    <td>int</td>
    <td>○</td>
    <td>通知時点での高さ（可変）</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>音声関連情報</td>
    <td rowspan=7></td>
    <td colspan=2>audio</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>音声関連情報</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>音声リソースURI</td>
    <td rowspan=6></td>
    <td colspan=1>uri</td>
    <td>String</td>
    <td>○</td>
    <td>音声のリソースURI。省略された場合は音声無し。但し、videoとaudioの両方が省略されることは無い。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>MIME Type</td>
    <td colspan=1>mimeType</td>
    <td>String</td>
    <td>○</td>
    <td>音声リソースのMIMEタイプ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サンプルレート</td>
    <td colspan=1>sampleRate</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのサンプルレート。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>チャンネル数</td>
    <td colspan=1>channels</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのチャンネル数。</td>
  <tr>
    <td>Extra</td>
    <td>サンプルサイズ</td>
    <td colspan=1>sampleSize</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのサンプルサイズ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ブロックサイズ</td>
    <td colspan=1>blockSize</td>
    <td>int</td>
    <td>○</td>
    <td>音声リソースのブロックサイズ。</td>
  </tr>
</table>

## <a name="videochat_hangup">VideoChat Hangup Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|VideoChat Hangup Event API|2.0.0|同期I/F|

### 概要
切断イベントを受領する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|videochat|
|Extra|アトリビュート名|attribute|String|-|hangup|
|Extra|セッションキー|sessionKey|String|-|セッションキー|
|Extra|コンフィグ|config|String|○|必要に応じてAPIキー等を格納する文字列|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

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
    <td>セッションキー</td>
    <td colspan="2" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="2" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>videochat</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>hangup</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">hangup</td>
    <td>Bundle</td>
    <td>-</td>
    <td>切断されたデバイスの情報を格納したオブジェクト。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan=4></td>
    <td>addressId</td>
    <td>String</td>
    <td>-</td>
    <td>切断されたデバイスのアドレス。</td>
  </tr>
</table>