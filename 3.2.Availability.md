## 目次
|API|機能概要|
|:--|:--|
|[Availability API](#availability)|Device Connect Managerが起動しているかどうかを確認する。|

## 機能概要
ホストデバイス上でDevice Connect Managerが起動しているかどうかを確認する機能を提供する。

## 参考API
Generic Open Terminal API ver 1.0 Availability API

## <a name="availability">Availability API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Availability API|2.0.0|同期I/F|

### 概要
<p>ホストデバイス上でDevice Connect Managerが起動しているかどうかを確認する。</p>
<p>
レスポンスが返ってきた場合、Device Connect Managerは起動している。
レスポンスのタイムアウトが発生した場合、その時点ではDevice Connect Managerは起動していないものと見なす。
</p>
<p>
本APIはDevice Connect Manager自身によって実装される。デバイスプラグインが本APIを実装する必要はない。
</p>

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action	|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|availability|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答|
