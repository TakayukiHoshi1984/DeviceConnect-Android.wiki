
## 目次
|API|機能概要|
|:--|:--|
|[GPIO Export API](#export)|出力/入力の種類を設定する。|
|[GPIO Digital API](#digital)|デジタルの入出力。|
|[GPIO Analog API](#analog)|アナログの入出力。|
|[GPIO Event API](#event)|定期的な値の取得。|

### 機能概要
General Purpose Input/Output（汎用入出力）にアクセスする機能を提供するProfile。

### 参考API
WebGPIO Draft Specification<br>
[https://rawgit.com/browserobo/WebGPIO/master/index.html](https://rawgit.com/browserobo/WebGPIO/master/index.html)


## <a name="export">GPIO Export API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Export API|1.0.0|同期I/F|

### 概要
出力/入力の種類を設定する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|gpio|
|Extra|アトリビュート|attribute|String|-|export|
|Extra|インターフェース|attribute|String|-|pin番号|
|Extra|値|mode|int|-|設定するモード<br>0:デジタルIN, 1:デジタルOUT, 2:アナログIN, 3:アナログOUT|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="stop">Drive Controller Stop API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Drive Controller Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスに移動停止命令を送る。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|drive_controller|
|Extra|取得対象属性|attribute|String|-|stop|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="rotate">Drive Controller Rotate API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Drive Controller Rotate API|2.0.0|同期I/F|

### 概要
スマートデバイスを指定された向きに回転を開始する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|drive_controller|
|Extra|取得対象属性|attribute|String|-|rotate|
|Extra|角度|angle|int|-|デバイスの方向(degree)<br>0~360|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|