
## 目次
|API|機能概要|
|:--|:--|
|[GPIO Export API](#export)|出力/入力の種類を設定する。|
|[GPIO Digital API GET](#digital_get)|デジタルの入力。|
|[GPIO Digital API PUT](#digital_put)|デジタルの出力。HIGHを出力。|
|[GPIO Digital API DELETE](#digital_delete)|デジタルの出力。LOWを出力。|
|[GPIO Digital API POST](#digital_post)|デジタルの出力。HIGH, LOWいずれかを出力|
|[GPIO Analog API GET](#analog_get)|アナログの入力。|
|[GPIO Analog API POST](#analog_post)|アナログの出力。PWMで出力。|
|[GPIO Change Event API](#onchange)|定期的な値の取得。|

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
|Extra|インターフェース|interface|String|-|pin番号|
|Extra|値|mode|int|-|設定するモード<br>0:デジタルIN, 1:デジタルOUT, 2:アナログIN, 3:アナログOUT|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="digital_get">GPIO Digital API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Digital API GET|1.0.0|同期I/F|

### 概要
指定されたPINからデジタル値 HIGH(1)またはLOW(1)を入力。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|gpio|
|Extra|アトリビュート|attribute|String|-|digital|
|Extra|インターフェース|interface|String|-|pin番号|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|処理結果|value|int|-|PINの値、HIGH(1) or LOW(0)が返ってくる。|

## <a name="digital_put">GPIO Digital API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Digital API PUT|1.0.0|同期I/F|

### 概要
指定されたPINにデジタル値のHIGH(1)を出力。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|gpio|
|Extra|アトリビュート|attribute|String|-|digital|
|Extra|インターフェース|interface|String|-|pin番号|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="digital_delete">GPIO Digital API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Digital API DELETE|1.0.0|同期I/F|

### 概要
指定されたPINにデジタル値のLOW(0)を出力。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|gpio|
|Extra|アトリビュート|attribute|String|-|digital|
|Extra|インターフェース|interface|String|-|pin番号|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="digital_post">GPIO Digital API POST
|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Digital API POST|1.0.0|同期I/F|

### 概要
指定されたPINにデジタル値のHIGH(1)またはLOW(0)を出力。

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
|Extra|アトリビュート|attribute|String|-|digital|
|Extra|インターフェース|interface|String|-|pin番号|
|Extra|値|value|int|-|出力する値<br>LOW(0), HIGH(1)|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="analog_get">GPIO Analog API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Analog API GET|1.0.0|同期I/F|

### 概要
指定されたPINのアナログ値を入力。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|gpio|
|Extra|アトリビュート|attribute|String|-|analog|
|Extra|インターフェース|interface|String|-|pin番号|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|値|value|int|-|指定したPINのアナログの値|

## <a name="analog_get">GPIO Analog API POST
|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Analog API GET|1.0.0|同期I/F|

### 概要
指定されたPINのアナログ値を出力。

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
|Extra|アトリビュート|attribute|String|-|analog|
|Extra|インターフェース|interface|String|-|pin番号|
|Extra|値|value|int|-|出力するアナログ値|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="onchange">GPIO Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|GPIO Change Event API|1.0.0|非同期I/F(イベントI/F)|

### 概要
各PINで、入力状態のモードに設定されているPINの値を定期的に送信する。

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
    <td>org.deviceconnect.action.EVENT</td>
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
    <td>gpio</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onchange</td>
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
    <td colspan="2" text-align="center">pins</td>
    <td>Bundle</td>
    <td>-</td>
    <td>各ピンの値</td>
  </tr>
 

</table>