
## 目次
|API|機能概要|
|:--|:--|
|[Camera Get Zoom API](#camera_get_zoom)|Cameraデバイスの現在の倍率を取得する。|
|[Camera Action Zoom API](#camera_action_zoom)|Cameraデバイスに対してレンズのズームイン・アウト依頼を送る。|

## 機能概要
スマートデバイス(Cameraデバイスなど）のズーム操作機能を提供するAPI。

## 参考API
なし


## <a name="camera_get_zoom">Camera Get Zoom API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Camera Get Zoom API|2.0.0|同期I/F|

### 概要
Cameraデバイスの現在の倍率を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|アクション|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|camera|
|Extra|アトリビュート|attribute|String|-|zoom|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|レスポンス送信先Receiver|-|ComponentName|-|呼び出し先Receiver名|
|Extra|リクエスト/レスポンスセッションID|requestCode|int|-|セッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|カメラの倍率|zoomPosition|int|カメラの倍率(%)<br>例)<br>QX-10の場合<br>0(%):拡大なし<br>50(%):倍率5倍での 拡大|


## <a name="camera_action_zoom">Camera Action Zoom API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Camera Action Zoom API|2.0.0|同期I/F|

### 概要
Cameraデバイスに対してレンズのズームイン・アウト依頼を送る。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|アクション|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|camera|
|Extra|アトリビュート|attribute|String|-|zoom|
|Extra|方向|direction|String|-|ズームの方向<br>"in"<br>"out"|
|Extra|動作|movement|String|-|ズームの動作<br>in-startで開始して in-stopで終了<br>1shotは開始してから所定位置まで動作する<br>maxはin-startと同じ動作を行う|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|レスポンス送信先Receiver|-|ComponentName|-|呼び出し先Receiver名|
|Extra|リクエスト/レスポンスセッションID|requestCode|int|-|セッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
