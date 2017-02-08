
## 目次
|API|機能概要|
|:--|:--|
|[Battery Status API](#battery)|スマートデバイスのバッテリー情報を取得する。|
|[Battery Status Charging API](#battery_charging)|スマートデバイスの充電状態フラグを取得する。|
|[Battery Status Charging Time API](#battery_charging_time)|スマートデバイスの充電完了時間を取得する。|
|[Battery Status Discharging Time API](#battery_discharging_time)|スマートデバイスの放電完了時間を取得する。|
|[Battery Status Level API](#battery_level)|スマートデバイスのバッテリー残量を取得する。|
|[Battery Status Charging Change Event API](#battery_onchargingchange)|スマートデバイスの充電状態変化通知を受領する。|
|[Battery Status Change Event API](#battery_onbatterychange)|スマートデバイスのバッテリー状態変化通知を受領する。|

### 機能概要
スマートデバイスのバッテリー情報を提供するAPI。

### 参考API
http://www.w3.org/TR/2012/CR-battery-status-20120508/


## <a name="battery">Battery Status API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Battery Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのバッテリー情報を取得する。
スマートデバイスのバッテリー情報として取得できない値がある場合は適切な値を代入してレスポンスを返却する。

### リクエスト

|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action	|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|battery|

### レスポンス

|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|charging|boolean|-|充電状態フラグ<br>充電中:true<br>非充電中:false|
|Extra|属性値|chargingTime|double|-|完全充電までの時間(秒) 満充電、もしくは、非充電中の場合は0 システムとして取得出来ない場合はDouble.MAX_VALUE|
|Extra|属性値|dischargingTime|double|-|完全放電までの時間(秒)充電中、もしくは、システムとして取得出来ない場合はDouble.MAX_VALUE|
|Extra|属性値|level|double|-|バッテリー残量をパーセンテージで示す。<br> 範囲 0.0 <= level <= 1.0|

## <a name="battery_charging">Battery Status Charging API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Battery Status Charging API|2.0.0|同期I/F|

### 概要
スマートデバイスの充電状態を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|	
|Extra|プロファイル名|profile|String|-|battery|
|Extra|取得対象属性|attribute|String|-|charging|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|charging|boolean|-|充電状態フラグ<br>充電中:true<br>非充電中:false|

## <a name="battery_charging_time">Battery Status Charging Time API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Battery Status Charging Time API|2.0.0|同期I/F|

### 概要
スマートデバイスのバッテリーの充電状態を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(Component)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|battery|
|Extra|取得対象属性|attribute|String|-|chargingTime|	
### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|chargingTime|double|-|完全充電までの時間(秒) 満充電、もしくは、非充電中の場合は0 システムとして取得出来ない場合はDouble.MAX_VALUE|


## <a name="battery_discharging_time">Battery Status Discharging Time API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Battery Status Discharging Time API|2.0.0|同期I/F|

### 概要
スマートデバイスのバッテリーの完全放電までの時間を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|ComponentName|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|battery|
|Extra|取得対象属性|attribute|String|-|dischargingTime|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|String|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|dischargingTime|double|-|完全放電までの時間(秒)充電中、もしくは、システムとして取得出来ない場合はDouble.MAX_VALUE|

## <a name="battery_level">Battery Status Level API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Battery Status Level API|2.0.0|同期I/F|

### 概要
スマートデバイスのバッテリー残量を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|battery|
|Extra|取得対象属性|attribute|String|-|level|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|level|double|-|バッテリー残量をパーセンテージで示す 範囲 0.0 <= level <= 1.0|

## <a name="battery_onchargingchange">Battery Status Charging Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Battery Status Charging Change Event API|2.0.0|同期I/F|

### 概要
スマートフォンもしくは周辺機器へ他方のスマートデバイスのバッテリーの充電状態が変化したことを通知する。<br>
充電中フラグの値がtrueからfalse、もしくは、falseからtrueへ変わった時にイベントが発行される。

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
    <td>battery</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onchargingchange</td>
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
    <td colspan="2" text-align="center">battery</td>
    <td>Bundle</td>
    <td>-</td>
    <td>バッテリーデータ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td ></td>
    <td >charging</td>
    <td>boolean</td>
    <td>-</td>
    <td>充電状態フラグ<br>充電中:true<br>非充電中:false</td>
  </tr>
</table>

## <a name="battery_onbatterychange">Battery Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Battery Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのバッテリーの状態が変化したことを通知する。
充電時間、放電時間、バッテリー残量の値が変わった時にイベントが発行される。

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
    <td>battery</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onbatterychange</td>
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
    <td colspan="2" text-align="center">battery</td>
    <td>Bundle</td>
    <td>-</td>
    <td>バッテリーデータ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan=3></td>
    <td >chargingTime</td>
    <td>double</td>
    <td>-</td>
    <td>完全充電までの時間(秒)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >dischargingTime</td>
    <td>double</td>
    <td>-</td>
    <td>完全放電までの時間(秒)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >level</td>
    <td>double</td>
    <td>-</td>
    <td>バッテリー残量をパーセンテージで示す。<br> 範囲 0.0 ＜＝ level ＜＝ 1.0</td>
  </tr>

</table>