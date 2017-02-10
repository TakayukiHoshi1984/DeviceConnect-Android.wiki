
## 目次
|API|機能概要|
|:--|:--|
|[WIFI Connection API](#Connection_wifi_get)|スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。|
|[WIFI Connection API](#Connection_wifi_put)|スマートデバイスのWIFI機能有効状態を有効に設定する。|
|[WIFI Connection API](#Connection_wifi_delete)|スマートデバイスのWIFI機能有効状態を無効に設定する。|
|[WIFI Connection Status Change Event API](#Connection_wifi_event)|スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Connection API](#Connection_bluetooth_get)|スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。|
|[Bluetooth Connection API](#Connection_bluetooth_put)|スマートデバイスのBluetooth機能有効状態を有効に設定する。|
|[Bluetooth Connection API](#Connection_bluetooth_delete)|スマートデバイスのBluetooth機能有効状態を無効に設定する。|
|[Bluetooth Connection Status Change Event API](#Connection_bluetooth_event)|スマートデバイスのBluetooth機能有効状態(ON/OFF)の変化通知を受領する。Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[Bluetooth Discoverable Status API](#Connection_bluetooth_discoverable_put)|スマートデバイスのBluetooth検索可能状態を有効に設定する。|
|[Bluetooth Discoverable Status API](#Connection_bluetooth_discoverable_delete)|スマートデバイスのBluetooth検索可能状態を無効に設定する。|
|[NFC Connection API](#Connection_nfc_get)|スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。|
|[NFC Connection API](#Connection_nfc_put)|スマートデバイスのNFC機能有効状態を有効に設定する。|
|[NFC Connection API](#Connection_nfc_delete)|スマートデバイスのNFC機能有効状態を無効に設定する。|
|[NFC Connection Status Change Event API](#Connection_nfc_event)|スマートデバイスのNFC機能有効状態(ON/OFF)の変化通知を受領する。NFC機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|
|[BLE Connection API](#Connection_ble_get)|スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。|
|[BLE Connection API](#Connection_ble_put)|スマートデバイスのBLE機能有効状態を有効に設定する。|
|[BLE Connection API](#Connection_ble_delete)|スマートデバイスのBLE機能有効状態を無効に設定する。|
|[BLE Connection Status Change Event API](#Connection_ble_event)|スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。|

## 機能概要
スマートデバイスとのネットワーク接続情報を提供するAPI。

## 参考API
無し

## <a name="Connection_wifi_get">WIFI Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|wifi|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|enable|boolean|-|WIFI機能有効状態<br>ON : true<br>OFF : false|

## <a name="Connection_wifi_put">WIFI Connection API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を有効に設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|wifi|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_wifi_delete">WIFI Connection API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのWIFI機能有効状態を無効に設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|wifi|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_wifi_event">WIFI Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|WIFI Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
WIFI機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。
	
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
    <td>org.deviceConnection.action.EVENT</td>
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
    <td>Connection</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onwifichange</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>Bundle</td>
    <td>-</td>
    <td>接続状態データ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>WIFI機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>

</table>

## <a name="Connection_bluetooth_get">BluetoothConnection API GET

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態(ON/OFF)を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|bluetooth|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|String|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|enable|boolean|-|Bluetooth機能有効状態<br>ON: true<br>OFF: false|


## <a name="Connection_bluetooth_put">BluetoothConnection API PUT

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を有効に設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|bluetooth|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_bluetooth_delete">BluetoothConnection API DELETE

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth機能有効状態を無効に設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|bluetooth|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_bluetooth_event">Bluetooth Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。	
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
    <td>org.deviceConnection.action.EVENT</td>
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
    <td>Connection</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onbluetoothchange</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>Bundle</td>
    <td>-</td>
    <td>Bluetooth機能有効状態データ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>Bluetooth機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>

</table>

## <a name="Connection_bluetooth_discoverable_put">Bluetooth Discoverable API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を有効に設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|インターフェース名|interface|String|-|bluetooth|
|Extra|取得対象属性|attribute|String|-|discoverable|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="Connection_bluetooth_discoverable_delete">Bluetooth Discoverable API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Bluetooth Discoverable Status API|2.0.0|同期I/F|

### 概要
スマートデバイスのBluetooth検索可能状態を無効に設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|インターフェース名|interface|String|-|bluetooth|
|Extra|取得対象属性|attribute|String|-|discoverable|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="Connection_nfc_get">NFC Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態(ON/OFF)を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|nfc|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|enable|boolean|-|NFC機能有効状態<br>ON : true<br>OFF : false|


## <a name="Connection_nfc_put">NFC Connection API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を有効に設定する。	

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|nfc|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="Connection_nfc_delete">NFC Connection API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのNFC機能有効状態を無効に設定する。	

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|nfc|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_nfc_event">NFC Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|NFC Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのWIFI機能有効状態(ON/OFF)の変化通知を受領する。
Bluetooth機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。	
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
    <td>org.deviceConnection.action.EVENT</td>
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
    <td>Connection</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onnfcchange</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>Bundle</td>
    <td>-</td>
    <td>NFC機能有効状態データ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>NFC機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>
</table>


## <a name="Connection_ble_get">BLE Connection API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|ble|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|属性値|enable|boolean|-|BLE機能有効状態<br>ON : true<br>OFF : false|

## <a name="Connection_ble_put">BLE Connection API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。	

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|ble|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_ble_delete">BLE Connection API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection API|2.0.0|同期I/F|

### 概要
スマートデバイスのBLE機能有効状態を有効に設定する。	

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|connection|
|Extra|取得対象属性|attribute|String|-|ble|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceConnection.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="Connection_ble_event">BLE Connection Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|BLE Connection Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスのBLE機能有効状態(ON/OFF)の変化通知を受領する。
BLE機能有効状態がONからOFFまたはOFFからONに変化したときに通知される。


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
    <td>org.deviceConnection.action.EVENT</td>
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
    <td>Connection</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onblechange</td>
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
    <td colspan="2" text-align="center">ConnectionStatus</td>
    <td>Bundle</td>
    <td>-</td>
    <td>BLE機能有効状態データ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td ></td>
    <td >enable</td>
    <td>boolean</td>
    <td>-</td>
    <td>BLE機能有効状態<br>ON: true<br>OFF: false</td>
  </tr>
</table>
