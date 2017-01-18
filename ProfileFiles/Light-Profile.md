
## 目次
|API|機能概要|
|:--|:--|
|[Light Status API](#light_status)|ライトを識別するIDなどを取得する。|
|[Light On API](#light_on)|ライトを点灯する。|
|[Light Off API](#light_off)|ライトを消灯する。|
|[Light Status Change API](#light_status_change)|ライトのステータスを変更する。|

## 機能概要
スマートデバイスのライト機能を提供するAPI。

## 参考API
なし

## <a name="light_status">Light Status API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Light Status API|2.0.0|同期I/F|

### 概要
ライトを識別するIDなどを取得するAPI。
スマートデバイスが認識しているライトデバイスの一覧を取得する。
取得できる情報には、ライトの識別子、ライトの名前と状態を持つ。


### リクエスト

|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|light|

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
    <td>レスポンス送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションID</td>
    <td colspan="2" text-align="center">requestCode</td>
    <td>int</td>
    <td>-</td>
    <td>クエスト/レスポンスセッションID</td>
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
    <td>ライト一覧</td>
    <td colspan="2" text-align="center">lights</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>ライト一覧を格納する配列。</td>
  </tr>
  <tr>
    <td>Extra</td>  
    <td>ライトID</td>
    <td rowspan="4"></td>
    <td >lightId</td>
    <td>String</td>
    <td>-</td>
    <td>ライトを識別するID。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ライト名</td>
    <td>name</td>
    <td>String</td>
    <td>-</td>
    <td>ライト名。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ライトの点灯状態</td>
    <td >on</td>
    <td>boolean</td>
    <td>-</td>
    <td>ライトの点灯状態を示す。<br>true: 点灯<br>false: 消灯</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コンフィグ</td>
    <td >config</td>
    <td>String</td>
    <td>-</td>
    <td>ライトに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>



## <a name="light_on">Light On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Light On API|2.0.0|同期I/F|

### 概要
スマートデバイスが持つライトを点灯する。

### リクエスト

|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|light|
|Extra|ライトID|lightId|String|○|操作の対象となるライト。省略された場合、デフォルトのライトが選択される。|
|Extra|ライトの明るさ|brightness|String|○|ライトの明るさを0.0-1.0で表す。|
|Extra|ライトの色|color|String|○|RGB形式の16進数で指定。|
|Extra|ライトの点滅間隔|flashing|String|○|点滅間隔をカンマ区切りの msecで点灯、消灯を繰り返し指定できる。このパラメータを指定しなかった場合は、 常時点灯。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="light_off">Light Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Light Off API|2.0.0|同期I/F|

### 概要
スマートデバイスが持つライトを消灯する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|light|
|Extra|ライトID|lightId|String|○|操作の対象となるライト。省略された場合、デフォルトのライトが選択される。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="light_status_change">Light Status Change API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Light Status Change API|2.0.0|同期I/F|

### 概要
スマートデバイスが持つライトのステータスを変更する。
ライトの色、明るさ及び、名前の変更ができる。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|light|
|Extra|ライトID|lightId|String|○|操作の対象となるライト。省略された場合、デフォルトのライトが選択される。|
|Extra|ライト名|name|String|○|ライト名|
|Extra|ライトの明るさ|brightness|String|○|ライトの明るさを0.0-1.0で表す。|
|Extra|ライトの色|color|String|○|RGB形式の16進数で指定。|
|Extra|ライトの点滅間隔|flashing|String|○|点滅間隔をカンマ区切りの msecで点灯、消灯を繰り返し指定できる。このパラメータを指定しなかった場合は、 常時点灯。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
