この文書のキーワード
* 「しなければならない（ MUST ）」
* 「してはならない（ MUST NOT ）」
* 「要求されている（ REQUIRED ）」
* 「することになる（ SHALL ）」
* 「することはない（ SHALL NOT ）」
* 「する必要がある（ SHOULD ）」
* 「しないほうがよい（ SHOULD NOT ）」
* 「推奨される（ RECOMMENDED ）」
* 「してもよい（ MAY ）」
* 「選択できる（ OPTIONAL ）」

は、[RFC 2119](https://www.ipa.go.jp/security/rfc/RFC2119JA.html)に記述されているように解釈される。

## API仕様
Device Connect Android Intent APIはDevice Connect RESTful APIで定義されたAPIを、Android Broadcast Receiver Intentで読み替えたAPIとする。

### アクション一覧
|Method|Action|
|:--|:--|
|GET|org.deviceconnect.action.GET|
|PUT|org.deviceconnect.action.PUT|
|POST|org.deviceconnect.action.POST|
|DELETE|org.deviceconnect.action.DELETE|


## Intentリクエスト
### 概要
ProfileのAPI仕様書において、リクエストIntentは、RESTfulで定義されたデータをDevice Connectシステム試作開発_抽象IFに基づきIntentのフォーマットに変換する。

### 共通パラメータ
アプリケーションはリクエストを送信する際、下記のパラメータを含めること。

|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Extra|アクセストークン|accessToken|String|右記参照|Authorization Create Access Token APIで取得したアクセストークン。Availability APIのみ省略可。それ以外のAPIでは必須。|

### リクエスト例
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediaPlayer|
|Extra|取得対象属性|attribute|String|-|media|
|Extra|メディアID|mediaId|String|-|メディアを識別するID。メディアIDは同プロファイルのMediaList APIで取得する。|
|Extra|アクセストークン|accessToken|String|-|Authorization Create Access Token APIで取得したアクセストークン。|

### Intent例
```
action: org.deviceconnect.action.GET
class: org.deviceconnect.android.plugin.XXXXXX/.XXXXXReceiver
extra:
    receiver: org.deviceconnect.android.manager/.DConnectBroadcastReceiver
    requestCode: 123456
    api: "gotapi"
    profile: "mediaPlayer"
    attribute: "media"
    serviceId: "xxxxxx.yyyyy.deviceconnect.org"
    mediaId: "xxxxxxx"
    accessToken: "xxxxxxx"
```



## Intentレスポンス
### 概要
ProfileのAPI仕様書において、以下のようなレスポンス、メッセージはIntentとして返される。

### 共通パラメータ
Device Connect Managerはレスポンスを返却する際に下記のパラメータを含める。デバイスプラグイン側で含める必要はない。

|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Extra|マネージャ名|product|String|-|Device Connect ManagerのAndroidアプリとしての名前。|
|Extra|バージョン|version|String|-|Device Connect Managerのバージョン名。|
|Extra|HMAC|hmac|String|右記参照|Device Connect Managerの正当性を示すための署名。アプリケーションが事前にHMAC生成鍵を送信していなかった場合は省略される。|

### メッセージ例

<table>
  <tr>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>備考</b></td>
  </tr>
  <tr>
    <td>イベントオブジェクト</td>
    <td colspan="2" text-align="left">playStatus</td>
    <td>object</td>
    <td>イベントの内容を保持するオブジェクト</td>
  </tr>
  <tr>
    <td>メディアID</td>
    <td rowspan="5"></td>
    <td text-align="right">mediaId</td>
    <td>String</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>マイムタイプ</td>
    <td text-align="right">mimeType</td>
    <td>String</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>再生状態</td>
    <td text-align="right">status</td>
    <td>String</td>
    <td>・"play" 再生<br>・"mute" ミュート<br>・"unmute" ミュート解除<br>・"pause" 一時停止<br>・"resume" 一時停止解除</td>
  </tr>
  <tr>
    <td>トラック番号</td>
    <td text-align="right">trackNo</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>トラック内の再生位置</td>
    <td text-align="right">pos</td>
    <td>int</td>
    <td>トラックの再生位置を秒単位で返す。</td>
  </tr>
</table>
### Intent例
```
action: org.deviceconnect.action.RESPONSE
class: org.deviceconnect.android.plugin.XXXXXX/.XXXXXReceiver
extra:
    receiver: org.deviceconnect.android.manager/.DConnectBroadcastReceiver
    requestCode: 123456
    result: 0
    product: "Device Connect Manager"
    version: "x.x"
    hmac: "xxxxxxx"
    playStatus:
          mediaId: "xxxxxxx"
          mimeType: "image/png"
          status: "play"
          trackNo: 1
          pos: 0
```

## エラーレスポンス
### 概要
ProfileのAPI仕様書において、リクエストに対するレスポンスは result が 0以外 のとき、以下の項目を含む。

### レスポンスの共通パラメータ
|Intent|物理名|データ型|説明|
|:--|:--|:--|:--|
|Extra|errorCode|int|エラー番号|
|Extra|errorMessage|String|エラー内容|

### エラー一覧
|エラーコード|エラー内容|
|:--|:--|
|1|原因不明のエラー|
|2|未サポートプロファイルエラー|
|3|未サポートアクション(HTTPメソッド)エラー|
|4|未サポートアトリビュートエラー|
|5|サービスID未設定エラー|
|6|デバイス発見失敗エラー|
|7|タイムアウトエラー|
|8|未知のインターフェースへのアクセスエラー|
|9|バッテリー低下による操作不能エラー|
|10|不正なリクエストパラメータエラー|
|11|認証エラー|
|12|アクセストークン有効期限切れエラー|
|13|アクセストークン未設定エラー|
|14|スコープ外へのアクセスエラー|
|15|認証時にクライアントIDを発見できなかったエラー|
|16|デバイス状態異常エラー|
|17|サーバー状態異常エラー|
## リソースへのアクセス方法
DeviceConnectManagerとデバイスプラグイン間のやりとりは、Intentで行なっているが、ファイルなどのバイナリのやりとりはContentProviderを用いて処理を行う。<br>
<br>
理由としてはIntentでは、1MBを超えるようなデータは送信することができないためである。AndroidAPIリファレンスなどにはバイナリデータに制限の説明はないが、、送信しようとするとエラーが発生する。この問題を回避するために、DeviceConnectでは、ContentProviderを使用してリソースのやりとりを行う。<br>
<br>
また、一度のやりとりで送信・受信できるバイナリの個数は1個とする。

### リソースの受信
デバイスにあるリソースをUIアプリから取得する場合の処理の流れを説明する。<br>
ここでのリソースは、デバイスが持っているデータであり、カメラであれば写真データあるいは動画データである。ここでは、配信中のストリーミングデータなどは扱わない。<br>
<br>
ファイルのリストは、File List APIで取得することができる。<br>
詳しくは、FileProfileのWikiを参照すること。<br>

#### 受信の流れ
1. デバイスプラグインは、デバイスから取得したデータを端末内のフォルダにファイルとして保存し、そのURIを返却する。
2. DeviceConnectManagerでは、返却されたURIをFilesプロファイルで取得できるURIに変換しUIアプリに返却する。<br>
**※Filesプロファイルについては、[こちら](https://github.com/TakayukiHoshi1984/DeviceConnect-JS/wiki/Specification#%E3%83%AA%E3%82%BD%E3%83%BC%E3%82%B9%E3%81%B8%E3%81%AE%E3%82%A2%E3%82%AF%E3%82%BB%E3%82%B9%E6%96%B9%E6%B3%95)を参照。**

3. UIアプリは、返却されたURIに対してデータを取得することで、ファイルのデータを取得することができる。

以下に大まかなシーケンス図を示す。<br>
<a href="img_Specification/resource_receive.png" target="_blank">
<img src="img_Specification/resource_receive.png" border="0"
 width="862" height="508" alt="" /></a><br>

### リソースの送信
UIアプリからデバイスへバイナリデータを送信する場合の処理の流れを説明する。

#### 送信の流れ
1. UIアプリからDeviceConnectManagerへはマルチパートを使いデータを送信する(すでにアップロードしたデータのURIを渡すことでもデータの送信が可能)。
2. DeviceConnectManagerは、送られてきたマルチパートのデータを解析し、バイナリデータ部分をContentProviderに保存してURIを作成する。
3. 作成したURIをDeviceConnectメッセージに格納し、デバイスプラグインへ通知する。
4. デバイスプラグインでは、ContentProviderを経由してバイナリデータを取得し、デバイスに送信する。

|マルチパートサンプル|
|:--|
|Content-Type: multipart/form-data;<br>boundary=----WebKitFormBoundaryp7MA4YWxkTrZu0gW<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="accessToken"<br><br>xxxxx<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="serviceId"<br><br>localhost.deviceconnect.org<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="path"<br><br>/test/test.png<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="mimeType"<br>image/png<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C<br>Content-Disposition: form-data; name="data"; filename="ic_launcher.png"<br>Content-Type: image/png<br>＜binary省略＞<br>----WebKitFormBoundaryE19zNvXGzXaLvS5C|

以下に大まかなシーケンス図を示す。<br>
<a href="img_Specification/resource_send.png" target="_blank">
<img src="img_Specification/resource_send.png" border="0"
 width="862" height="508" alt="" /></a><br>
