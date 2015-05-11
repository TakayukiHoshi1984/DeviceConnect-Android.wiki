
## 目次
|API|機能概要|
|:--|:--|
|[FileDescriptor Open API](#filedescriptor_open)|スマートデバイスのファイルを開くように要求する。ここで使用するメディアIDは、File APIで取得できる。|
|[FileDescriptor Close API](#filedescriptor_close)|スマートデバイスのファイルを閉じるように要求する。|
|[FileDescriptor Read API](#filedescriptor_read)|スマートデバイスのファイルを指定したサイズ分取得する。スマートデバイスのファイルが読み込み完了していない場合には、再度このAPIを呼び出して取得を行う。|
|[FileDescriptor Write API](#filedescriptor_write)|スマートデバイスのファイルへの書き込みを要求する。|
|[FileDescriptor WatchFile Event API](#filedescriptor_watch)|スマートデバイスのファイルの更新時間が変化したことを通知する。スマートデバイスのファイルへの書き込みが発生した時にイベントが発行される。|

## 機能概要
スマートフォンまたは周辺機器から他方のスマートデバイスに対してのファイルディスクリプタ操作機能を提供するAPI。

## 参考API
http://nodejs.org/api/fs.html

## <a name="filedescriptor_open">FileDescriptor Open API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Open API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルを開くように要求する。
ここで使用するメディアIDは、File APIで取得できる。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|	
|Extra|プロファイル名|profile|String|-|file_descriptor|
|Extra|取得対象属性|attribute|String|-|open|
|Extra|ファイルパス|path|String|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|
|Extra|フラグ|flag|String|-|"r"読み込みのみ<br>"rw" 読み込み＆書き込み"|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="filedescriptor_close">FileDescriptor Close API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Close API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルを閉じるように要求する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|	
|Extra|プロファイル名|profile|String|-|file_descriptor|
|Extra|取得対象属性|attribute|String|-|open|
|Extra|ファイルパス|path|String|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="filedescriptor_read">FileDescriptor Read API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Read API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルを指定したサイズ分取得する。
スマートデバイスのファイルが読み込み完了していない場合には、再度このAPIを呼び出して取得を行う。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|	
|Extra|プロファイル名|profile|String|-|file_descriptor|
|Extra|取得対象属性|attribute|String|-|read|
|Extra|ファイルパス|path|String|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|
|Extra|読み込みサイズ|length|long|-|一度の読み込みで取得する最大サイズ。<br>length ＞ 0|
|Extra|読み込み開始位置|position|long|○|読み込みファイルの開始位置を指定する。省略された場合には、現在ファイルが読み込んでいる位置から読み込む。<br>position >= 0|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|データサイズ|size|int|-|読み込んだデータのサイズ|
|Extra|データ|fileData|String|-|読み込んだデータをdata URI schemeの形式で設定する|
	

## <a name="filedescriptor_write">FileDescriptor Write API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor Write API|2.0.0|同期I/F|

### 概要
スマートデバイスのファイルへの書き込みを要求する。	

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|	
|Extra|プロファイル名|profile|String|-|file_descriptor|
|Extra|取得対象属性|attribute|String|-|write|
|Extra|ファイルパス|path|String|-|ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。|
|Extra|URI|uri|String|-|書き込むデータを保存したファイルのContentProviderのURI|
|Extra|ファイルオフセット|position|long|○|ファイルの書き込み開始位置を指定する。省略された場合には、現在ファイルが書き込んでいる位置から書き込む。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="filedescriptor_watch">FileDescriptor WatchFile Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|FileDescriptor WatchFile Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのファイルの更新時間が変化したことを通知する。
スマートデバイスのファイルへの書き込みが発生した時にイベントが発行される。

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
    <td>file_descriptor</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onwatchfile</td>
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
    <td colspan="2" text-align="center">file</td>
    <td>Bundle</td>
    <td>-</td>
    <td>ファイルデータ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ファイルパス</td>
    <td rowspan=3></td>
    <td >path</td>
    <td>String</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに異なる。ディレクトリを指定した場合はエラーを返す。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >curr</td>
    <td>String</td>
    <td>-</td>
    <td>現在の更新時間（RFC 3339)。<br>例: "2014-01-01T00:00:00+0900"</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >prev</td>
    <td>String</td>
    <td>-</td>
    <td>以前の更新時間（RFC 3339）。<br>例: "2014-01-01T00:00:00+0900"</td>
  </tr>

</table>