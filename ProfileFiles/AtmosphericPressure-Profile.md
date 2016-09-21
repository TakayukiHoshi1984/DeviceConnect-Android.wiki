
## 目次
| API                                 |機能概要|
|:------------------------------------|:------|
|[Atmospheric Pressure Get API](#atmospheric_pressure_get)|気圧を取得します。|

## 機能概要
気圧の値を取得する機能を提供するAPI。

## 参考API
なし

## <a name="atmospheric_pressure_get">Atmospheric Pressure Get API</a>

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Atmospheric Pressure Get API|2.0.0|同期I/F|

### 概要
スマートデバイスの気圧情報を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|atmosphericPressure|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|気圧| atmosphericPressure |String|-|気圧<br>単位: ヘクトパスカル(hPa)|
|Extra|タイムスタンプ|timeStamp|long|-|気圧を計測した時間|
|Extra|タイムスタンプ文字列|timeStampString|String|-|タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/- HHMM」の形式で返す。|
