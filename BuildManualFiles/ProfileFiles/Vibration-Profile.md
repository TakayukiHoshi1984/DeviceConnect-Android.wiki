
## 目次
|API|機能概要|
|:--|:--|
|[Vibration Start API](#vibration_start)|スマートデバイスに対してバイブ鳴動依頼を送る (どのスマートデバイスを振動させるか、振動パターンの選択)。|
|[Vibration Stop API](#vibration_stop)|スマートデバイスに対してバイブ鳴動停止依頼を送る。|

## 機能概要
スマートデバイスのバイブレーション操作機能を提供するAPI。

## 参考API
http://www.w3.org/TR/2013/CR-vibration-20130723/

## <a name="vibration_start">Vibration Start API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Vibration Start API|2.0.0|同期I/F|

### 概要
スマートデバイスに対してバイブ鳴動依頼を送る (どのスマートデバイスを振動させるか、振動パターンの選択)。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|vibration|
|Extra|取得対象属性|attribute|String|-|vibrate|
|Extra|属性値|pattern|String|○|カンマ区切りで、震える、止まるを繰り返しバイブレーションする。カンマ区切りされていない場合は、そのms分バイブレーションする。省略された場合は、デバイス毎のMax値分バイブレーションする。デバイス毎にMax値が設定されていない場合は、500ms分バイブレーションする。例)100, 100, 100, 100|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="vibration_stop">Vibration Stop API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Vibration Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスに対してバイブ鳴動停止依頼を送る。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|vibration|
|Extra|取得対象属性|attribute|String|-|vibrate|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


