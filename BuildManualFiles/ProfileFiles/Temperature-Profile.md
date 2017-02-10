## 目次
|API|機能概要|
|:--|:--|
|[Temperature API](#temperature)|温度を取得する。|

## 機能概要
スマートデバイスが計測した温度を取得する機能を提供するAPI。

## 参考API
なし

## <a name="temperature">Temperature API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Temperature API|2.0.0|同期I/F|

### 概要
スマートデバイスの温度を取得する機能を提供する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|	
|Extra|プロファイル名|profile|String|-|temperature|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|温度|tempareture|double|-|温度センサーが検知した室温の温度を通知する。|
|Extra|タイプ|type|int|-|摂氏か華氏かのType<br>1:摂氏<br>2:華氏|
