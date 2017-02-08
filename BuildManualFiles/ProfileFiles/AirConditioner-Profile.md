
## 目次
|API|機能概要|
|:--|:--|
|[AirConditioner Get Power Status API](#airconditioner_get_power_status)|スマートデバイスの電源状態を取得する。|
|[AirConditioner Power On API](#airconditioner_power_on)|スマートデバイスの電源を付ける。|
|[AirConditioner Power Off API](#airconditioner_power_off)|スマートデバイスの電源を消す。|
|[AirConditioner Get Operation Power Saving API](#airconditioner_get_operation_power_saving)|スマートデバイスの節電動作設定を取得する。|
|[AirConditioner Set Operation Power Saving API](#airconditioner_set_operation_power_saving)|スマートデバイスの節電動作設定を設定する。|
|[AirConditioner Get Operation Mode Setting API](#airconditioner_get_operation_mode_setting)|スマートデバイスの運転モード設定を取得する。|
|[AirConditioner Set Operation Mode Setting API](#airconditioner_set_operation_mode_setting)|スマートデバイスの運転モード設定を設定する。|
|[AirConditioner Get Room Temperature API](#airconditioner_get_room_temperature)|スマートデバイスの室温計測値を取得する。|
|[AirConditioner Get Temperature Value API](#airconditioner_get_temperature_value)|スマートデバイスの温度設定値を取得する。|
|[AirConditioner Set Temperature Value API](#airconditioner_set_temperature_value)|スマートデバイスの温度設定値を設定する。|
|[AirConditioner Get Air Flow Value API](#airconditioner_get_air_flow_value)|スマートデバイスの風量設定値を取得する。|
|[AirConditioner Set Air Flow Value API](#airconditioner_set_air_flow_value)|スマートデバイスの風量設定値を設定する。|
|[AirConditioner Get ECHONET Lite Property API](#airconditioner_get_echonet_lite_property)|スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する。（必須プロパティのみ）|
|[AirConditioner Set ECHONET Lite Property API](#airconditioner_set_echonet_lite_property)|スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う。（必須プロパティのみ）|

## 機能概要
スマートデバイスが持つエアーコンディショナー機器を操作する機能を提供するAPI。

## 参考API
### ECHONET Lite
http://echonet.jp/spec_g/

## <a name="airconditioner_get_power_status">AirConditioner Get Power Status API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Power Status API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源状態を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|電源状態|powerstate|String|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|

## <a name="airconditioner_power_on">AirConditioner Power On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Power On API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を付ける。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_power_off">AirConditioner Power Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Power Off API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を消す。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_operation_power_saving">AirConditioner Get Operation Power Saving API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Operation Power Saving API|2.0.0|同期I/F|

### 概要
スマートデバイスの節電動作設定を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|operationpowersaving|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|節電動作設定|operationpowersaving|String|-|PowerSaving：節電動作中<br>Normal：通常動作中<br>Unknown：不明|

## <a name="airconditioner_set_operation_power_saving">AirConditioner Set Operation Power Saving API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Operation Power Saving API|2.0.0|同期I/F|

### 概要
スマートデバイスの節電動作設定を設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|operationpowersaving|
|Extra|節電動作設定|operationpowersaving|String|-|PowerSaving：節電動作中<br>Normal：通常動作中|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_operation_mode_setting">AirConditioner Get Operation Mode Setting API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Operation Mode Setting API|2.0.0|同期I/F|

### 概要
スマートデバイスの運転モード設定を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|operationmodesetting|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|運転モード設定|operationmodesetting|String|-|Automatic:自動<br>Cooling:冷房<br>Heating:暖房<br>Dehumidification:除湿<br>AirCirculator:送風<br>Other:その他|

## <a name="airconditioner_set_operation_mode_setting">AirConditioner Set Operation Mode Setting API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Operation Mode Setting API|2.0.0|同期I/F|

### 概要
スマートデバイスの運転モード設定を設定する

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|operationmodesetting|
|Extra|運転モード設定|operationmodesetting|String|-|Automatic:自動<br>Cooling:冷房<br>Heating:暖房<br>Dehumidification:除湿<br>AirCirculator:送風<br>Other:その他|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_room_temperature">AirConditioner Get Room Temperature API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Room Temperature API|2.0.0|同期I/F|

### 概要
スマートデバイスの室温計測値を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|roomtemperature|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|室内温度計測値|roomtemperature|number|-|-127〜125 (℃)|

## <a name="airconditioner_get_temperature_value">AirConditioner Get Temperature Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Temperature Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度設定値を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|temperaturevalue|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|温度設定値|temperaturevalue|number|-|0〜50 (℃)|

## <a name="airconditioner_set_temperature_value">AirConditioner Set Temperature Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Temperature Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度設定値を設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|temperaturevalue|
|Extra|温度設定値|temperaturevalue|number|-|0〜50 (℃)|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_air_flow_value">AirConditioner Get Air Flow Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get Air Flow Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの風量設定値を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|airflowvalue|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|風量設定値|airflowvalue|number|-|0.0〜1.0|
|Extra|風量自動モード設定|airflowauto|boolean|-|“true” : 自動モード有効<br>“false” : 自動モード無効|

## <a name="airconditioner_set_air_flow_value">AirConditioner Set Air Flow Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set Air Flow Value API|2.0.0|同期I/F|

### 概要
スマートデバイスの風量設定値を設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|airflowvalue|
|Extra|風量設定値|airflowvalue|number|○(注1)|0.0〜1.0|
|Extra|風量自動モード設定|airflowauto|boolean|○(注2)|“true” : 自動モード有効<br>“false” : 自動モード無効|
※(注1) 風量自動モード設定を"true"設定した時のみ省略可。<br>
※(注2) 省略時及びfalse設定時は、「風量設定値」が反映される。

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="airconditioner_get_echonet_lite_property">AirConditioner Get ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Get ECHONET Lite  Property API|2.0.0|同期I/F|

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する（必須プロパティのみ）。<br>
※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|enlproperty|
|Extra|取得プロパティのEPC|epc|String|-|取得するプロパティのEPCをカンマ区切りで列挙。10進または16進(0xXX)の値|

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
    <td>プロパティ</td>
    <td colspan="2" text-align="center">properties</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>プロパティを格納する配列</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>EPC</td>
    <td rowspan=2></td>
    <td >epc</td>
    <td>string</td>
    <td>-</td>
    <td>EPC</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>設定値</td>
    <td >value</td>
    <td>string</td>
    <td>-</td>
    <td>設定内容</td>
  </tr>
</table>

## <a name="airconditioner_set_echonet_lite_property">AirConditioner Set ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|AirConditioner Set ECHONET Lite Property API|2.0.0|同期I/F|

### 概要
スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う（必須プロパティのみ）。<br>
※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|airconditioner|
|Extra|取得対象属性|attribute|String|-|enlproperty|
|Extra|EPC|epc|String|-||
|Extra|設定値|value|String|-||

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

