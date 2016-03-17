
## 目次
|API|機能概要|
|:--|:--|
|[GPIO Export API](#export)|出力/入力の種類を設定する。|
|[GPIO Digital API](#digital)|デジタルの入出力。|
|[GPIO Analog API](#analog)|アナログの入出力。|


### 機能概要
General Purpose Input/Output（汎用入出力）にアクセスする機能を提供するProfile。

### 参考API
WebGPIO Draft Specification<br>
[https://rawgit.com/browserobo/WebGPIO/master/index.html](https://rawgit.com/browserobo/WebGPIO/master/index.html)


## <a name="move">Drive Controller Move API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Drive Controller Move API|2.0.0|同期I/F|

### 概要
スマートデバイスを指定された方向に移動開始する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|drive_controller|
|Extra|取得対象属性|attribute|String|-|move|
|Extra|角度|angle|int|-|デバイスの方向(degree)<br>0~360|
|Extra|速度|speed|double|-|デバイスの動く速度<br>0.0~1.0|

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
