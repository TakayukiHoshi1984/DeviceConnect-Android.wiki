
## 目次
|API|機能概要|
|:--|:--|
|[PowerMeter Get Power State API](#powermeter_get_power_state)|スマートデバイスの電源状態を取得する。|
|[PowerMeter Power On API](#powermeter_power_on)|スマートデバイスの電源を付ける。|
|[PowerMeter Power Off API](#powermeter_power_off)|スマートデバイスの電源を消す。|
|[PowerMeter Get Integrated Power Value API](#powermeter_get_integrated_power_value)|スマートデバイスが計測した積算電力量を取得する。|
|[PowerMeter Get Instantaneous Power Value API](#powermeter_get_instantaneous_power_value)|スマートデバイスが計測した瞬間電力量を取得する。|

## 機能概要
スマートデバイスが計測した電力を取得する機能を提供するAPI。

## 参考API
### ECHONET Lite
http://echonet.jp/spec_g/

## <a name="powermeter_get_power_state">PowerMeter Get Power State API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Power State API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源状態を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|powermeter|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|電源状態|powerstate|String|-|ON:電源オン<br>OFF:電源オフ<br>UNKNOWN:不明|

## <a name="powermeter_power_on">PowerMeter Power On API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeter Power On API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を付ける。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|powermeter|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="powermeter_power_off">PowerMeter Power Off API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeter Power Off API|2.0.0|同期I/F|

### 概要
スマートデバイスの電源を消す。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|powermeter|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="powermeter_get_integrated_power_value">PowerMeter Get Integrated Power Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Integrated Power Value API|2.0.0|同期I/F|

### 概要
スマートデバイスが計測した積算電力量を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|powermeter|
|Extra|取得対象属性|attribute|String|-|integratedpowervalue|
|Extra|取得日付|date|String|○|RFC 3339 例: "2014-01-01T00:00:00+0900"|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|積算電力量|integratedpowervalue|double[]|-|サイズが24のdoubleの配列。各値は積算電力量を表す実数。単位はWh。時間順に格納されているため、最初の要素は24時間前のもの。<br>たとえば2015-08-24T15:14:00+0900と指定すると、<br> 0 : 2015-08-23T15:00 ~ 15:59<br>:<br>23 :2015-08-24T14:00 ~ 14:59<br>各要素の値は上記の各時間帯に対応する。|

## <a name="powermeter_get_instantaneous_power_value">PowerMeter Get Instantaneous Power Value API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|PowerMeger Get Instantaneous Power Value API|2.0.0|同期I/F|

### 概要
スマートデバイスが計測した瞬間電力量を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|powermeter|
|Extra|取得対象属性|attribute|String|-|instantaneouspowervalue|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|瞬間電力量|instantaneouspowervalue|double|-|瞬間電力量を表す実数。単位は1W。|
