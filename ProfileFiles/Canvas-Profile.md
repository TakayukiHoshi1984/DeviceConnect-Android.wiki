## 目次
| API                                 |機能概要|
|:------------------------------------|:------|
|[Canvas Draw Image API](#canvas_draw_image)      |デバイスに画像を描画する。|
|[Canvas Delete Image API](#canvas_delete_image)      |デバイスに描画した画像を削除する。|
## 機能概要
デバイスに画像を描画・削除する機能を提供するAPI。

## 参考API
W3C HTML Canvas 2D Context (11 Drawing images to the canvas)<br>
http://www.w3.org/TR/2dcontext/#drawing-images-to-the-canvas

##  <a name="canvas_draw_image">Canvas Draw Image API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Canvas Draw Image API|2.0.0|同期I/F|

### 概要
デバイスに画像を描画する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|アクション|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|canvas|
|Extra|アトリビュート|attribute|String|-|drawimage|
|Extra|MIMEタイプ|mimeType|String|○|表示する画像のMimeType。|
|Extra|ファイルのbinary|data|byte[]|○|表示する画像ファイルのbinary。uriと同時に省略することはできない。両方指定した場合の挙動は未定義。|
|Extra|ファイルのURI|uri|String|○|表示する画像ファイルのURI。dataと同時に省略することはできない。両方指定した場合の挙動は未定義。|
|Extra|デバイスが持つ空間の左上を原点としたx座標|x|int|○|0～デバイスの空間領域。等倍描画モードの場合のみ有効。|
|Extra|デバイスが持つ空間の左上を原点としたy座標|y|int|○|0～デバイスの空間領域。等倍描画モードの場合のみ有効。|
|Extra|画像描画モード|mode|String|○|(省略時)：等倍描画モード。座標(x, y)に画像の左上隅がくるように描画する。<br>scales：スケールモード。アスペクト比を保持して最大限に拡大して画面中央に描画する。x, y座標は無効。<br>fills：フィルモード。等倍の画像を並べて画面全体に敷き詰めるように描画する。x, y座標は無効。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|レスポンス送信先Receiver|-|ComponentName|-|呼び出し先Receiver名|
|Extra|リクエスト/レスポンスセッションID|requestCode|int|-|セッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|



##  <a name="canvas_delete_image">Canvas Delete Image API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Canvas Delete Image API|2.0.0|同期I/F|

### 概要
デバイスに描画した画像を削除する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|アクション|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|canvas|
|Extra|アトリビュート|attribute|String|-|drawimage|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|レスポンス送信先Receiver|-|ComponentName|-|呼び出し先Receiver名|
|Extra|リクエスト/レスポンスセッションID|requestCode|int|-|セッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
