
## 目次
|API|機能概要|
|:--|:--|
|[TV Get Power Status API](#tv_get_power_status)|スマートデバイスの電源状態を取得する。|
|[TV Power On API](#tv_power_on)|スマートデバイスの電源をオンにする。|
|[TV Power Off API](#tv_power_off)|スマートデバイスの電源をオフにする。|
|[TV Change Channel API](#tv_change_channel)|スマートデバイスのチャンネルを変更する。|
|[TV Change Volume API](#tv_change_volume)|スマートデバイスの音量を変更する。|
|[TV Change Broadcast Wave API](#tv_change_broadcast_wave)|スマートデバイスの選択放送波を変更する。|
|[TV Mute On API](#tv_mute_on)|スマートデバイスのミュートをオンにする。|
|[TV Mute Off API](#tv_mute_off)|スマートデバイスのミュートをオフにする。|
|[TV Get ECHONET Lite Property API](#tv_get_echonet_lite_property)|スマートデバイスがサポートしているECHONET Lite 機器オブジェクトプロパティの設定内容を取得する。（必須プロパティのみ）|
|[TV Set ECHONET Lite Property API](#tv_set_echonet_lite_property)|該当デバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う。（必須プロパティのみ）|

## 機能概要
スマートデバイスが持つTV機器を操作する機能を提供するAPI。<br>
※TV:television

## 参考API
### ECHONET Lite
http://echonet.jp/spec_g/

## <a name="tv_get_power_status">TV Get Power Status API


|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Get Power Status API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源状態を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|電源状態|powerstate|string|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|

## <a name="tv_power_on">TV Power On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Power On API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源をオンにする。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|


### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|電源状態|powerstate|string|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|


## <a name="tv_power_off">TV Power Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Power Off API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源をオフにする。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|電源状態|powerstate|string|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|

## <a name="tv_change_channel">TV Change Channel API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Change Channel API|2.0.0|同期I/F|

### 概要
スマートデバイスのチャンネルを変更する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|
|Extra|取得対象属性|attribute|String|-|channel|
|Extra|選局|tuning|string|○|“1”〜”12”：チャンネル番号|
|Extra|操作|control|string|○|“next”:次局選局<br>“previous”:前局選局|


### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="tv_change_volume">TV Change Volume API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Change Volume API|2.0.0|同期I/F|

### 概要
スマートデバイスの音量を変更する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|
|Extra|取得対象属性|attribute|String|-|volume|
|Extra|操作|control|string|-|“up”:ボリュームを上げる<br>“down”:ボリュームを下げる|


### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



## <a name="tv_change_broadcast_wave">TV Change Broadcast Wave API


|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Change Broadcast Wave API|2.0.0|同期I/F|

### 概要
スマートデバイスの選択放送波を変更する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|
|Extra|取得対象属性|attribute|String|-|broadcastwave|
|Extra|放送波選択|select|string|-|“DTV”:地上波デジタル放送<br>“BS”:BS放送波<br>“CS”:CS放送波|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="tv_mute_on">TV Mute On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Mute On API|2.0.0|同期I/F|

### 概要
スマートデバイスのミュートをオンにする。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|
|Extra|取得対象属性|attribute|String|-|mute|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="tv_mute_off">TV Mute Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Mute Off API|2.0.0|同期I/F|

### 概要
スマートデバイスのミュートをオフにする。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|
|Extra|取得対象属性|attribute|String|-|mute|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="tv_get_echonet_lite_property">TV Get ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Get ECHONET Lite Property API|2.0.0|同期I/F|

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
|Extra|プロファイル名|profile|String|-|tv|
|Extra|取得対象属性|attribute|String|-|enlproperty|
|Extra|取得プロパティのEPC|epc|string|-|取得するプロパティのEPCをカンマ区切りで列挙。|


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

## <a name="tv_set_echonet_lite_property">TV Set ECHONET Lite Property API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|TV Set ECHONET Lite Property API|2.0.0|同期I/F|

### 概要
該当デバイスがサポートしているECHONET Lite 機器オブジェクトプロパティに設定を行う（必須プロパティのみ）。<br>
※enlproperty:ECHONET Lite Propertyのこと。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|tv|
|Extra|取得対象属性|attribute|String|-|enlproperty|
|Extra|EPC|epc|string|-|EPC|
|Extra|設定値|value|string|-|設定内容|


### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

