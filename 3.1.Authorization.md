
## 目次
| API                                 |機能概要|
|:------------------------------------|:------|
|[Authorization Create Client API](#authorization_create_client)      |クライアントを作成する。|
|[Authorization Create Access Token API](#authorization_access_token)|アクセストークンを作成する。|

## 機能概要
Local OAuthのクライアントを操作する機能を提供するAPI。

## 参考API
OMA Generic Open Terminal API ver 1.0

##  <a name="authorization_create_client">Authorization Create Client API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Authorization Create Client API|2.0.0|同期I/F|

### 概要
Device Connect ManagerにLocal OAuthを行うためのクライアントの作成要求を行う。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|アクション|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|authorization|
|Extra|アトリビュート|attribute|String|-|grant|
|Extra|オリジン|origin|String|-|ネイティブアプリをユニークに識別するための値。Androidアプリであれば、アプリのパッケージ名を指定する。iOSアプリの場合にはBundle identifierを指定する。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|レスポンス送信先Receiver|-|ComponentName|-|呼び出し先Receiver名|
|Extra|リクエスト/レスポンスセッションID|requestCode|int|-|セッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|clientId|String|-|クライアントを識別するためのID.|

##  <a name="authorization_access_token">Authorization Create Access Token API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Authorization Create Access Token API|2.0.0|同期I/F|

### 概要
Device Connect ManagerにLocal OAuthを行うためのアクセストークンの作成要求を行う。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|authorization|
|Extra|取得対象属性|attribute|String|-|accesstoken|
|Extra|クライアントID|clientId|String|-|Authorization Create Client APIで取得したclientIdを使用する。|
|Extra|スコープ|scope|String|-|使用するプロファイルの一覧をカンマ区切りで定義する。<br>例)"file,notification,vibration"|
|Extra|アプリケーション名|applicationName|String|-|承認確認画面に表示するアプリケーション名を指定する。<br>例:「Twitterイベントプラグイン」と指定した場合は、「TwitterイベントプラグインがdConnectにアクセスする許可をしますか？」と確認メッセージが表示される。|

### レスポンス
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="2" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>備考</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td> 操作内容 </td>
    <td colspan="2" text-align="left">-</td>
    <td> String </td>
    <td>org.deviceconnect.action.RESPONSE</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="2" text-align="left">-</td>
    <td> ComponentName </td>
    <td>レスポンス送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションID</td>
    <td colspan="2" text-align="left"> requestCode </td>
    <td>int</td>
    <td>リクエスト/レスポンスセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>処理結果</td>
    <td colspan="2" text-align="left">result</td>
    <td>int</td>
    <td>0: 正常応答<br>0以外: 異常応答</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>アクセストークン</td>
    <td colspan="2" text-align="left">accessToken</td>
    <td>String</td>
    <td>アクセストークン。<br>各プロファイルにアクセスする場合に必要になる。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>スコープ配列</td>
    <td colspan="2" text-align="left">scopes</td>
    <td>Bundle[]</td>
    <td>スコープの有効期限一覧を格納する配列</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>スコープ</td>
    <td rowspan="2"></td>
    <td text-align="right">scope</td>
    <td>String</td>
    <td>スコープのプロファイル名。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>スコープの有効期限</td>
    <td text-align="right">expirePeriod</td>
    <td>long</td>
    <td>アクセストークンの有効期限。スコープ毎に設定されている。
アクセストークンが作成されてから使用できる間の時間(秒)を返す。
この時間を過ぎるとアクセストークンが使用できなくなる。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>失効日時</td>
    <td colspan="2" text-align="left">expire</td>
    <td>long</td>
    <td>スコープ毎のアクセストークンの失効時刻のうち、直近の時刻(UNIX時間)。</td>
  </tr>

</table>
