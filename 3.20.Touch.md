## 目次
|API|機能概要|
|:--|:--|
|[Touch API](#touch)|デバイスでタッチ(touchstart,touchendされた後)されたことを通知する。|
|[Touch Start API](#touch_start)|デバイスでタッチが開始されたことを通知する。|
|[Touch End API](#touch_end)|デバイスでタッチが終了されたことを通知する。|
|[Double Tap API](#double_tap)|デバイスでダブルタップされていることを通知する。|
|[Touch Move API](#touch_move)|デバイスでタッチされ続けていることを通知する。|
|[Touch Cancel API](#touch_cancel)|デバイスでタッチがキャンセルされたことを通知する。|

## 機能概要
スマートデバイス上でのタッチイベントを通知するAPI。

## 参考API
http://www.w3.org/TR/2013/REC-touch-events-20131010/


## <a name="touch">Touch API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチ(touchstart,touchendされた後)されたことを通知する。

### メッセージ
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="3" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="3" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>touch</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ontouch</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >x</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
  </tr>

</table>


## <a name="touch_start">Touch Start API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch Start API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチが開始されたことを通知する。

### メッセージ
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="3" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="3" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>touch</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ontouchstart</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >x</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
  </tr>

</table>


## <a name="touch_end">Touch End API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch End API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチが終了されたことを通知するイベント。

### メッセージ
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="3" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="3" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>touch</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ontouchend</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >x</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
  </tr>

</table>


## <a name="double_tap">Double Tap API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Double Tap API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでダブルタップされたことを通知するイベント。

### メッセージ
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="3" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="3" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>touch</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ondoubletap</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >x</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
  </tr>

</table>

## <a name="touch_move">Touch Move API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch Move API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチされ続けていることを通知するイベント。

### メッセージ
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="3" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="3" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>touch</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ontouchmove</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >x</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
  </tr>

</table>

## <a name="touch_cancel">Touch Cancel API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Touch Cancel API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスでタッチがキャンセルされたことを通知するイベント。

### メッセージ
<table>
  <tr>
    <td><b>Intent</b></td>
    <td><b>論理名</b></td>
    <td colspan="3" text-align="center"><b>物理名</b></td>
    <td><b>データ型</b></td>
    <td><b>省略</b></td>
    <td><b>設定値</b></td>
  </tr>
  <tr>
    <td>Action</td>
    <td>操作内容</td>
    <td colspan="3" text-align="center">-</td>
    <td>String</td>
    <td>-</td>
    <td>org.deviceconnect.action.EVENT</td>
  </tr>
  <tr>
    <td>Component</td>
    <td>呼び出し先Receiver名</td>
    <td colspan="3" text-align="center">-</td>
    <td>ComponentName</td>
    <td>-</td>
    <td>リクエスト送信先Receiver</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サービスID</td>
    <td colspan="3" text-align="center">serviceId</td>
    <td>String</td>
    <td>-</td>
    <td>取得対象スマートデバイス</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プロファイル名</td>
    <td colspan="3" text-align="center">profile</td>
    <td>String</td>
    <td>-</td>
    <td>touch</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ontouchcancel</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>セッションキー</td>
    <td colspan="3" text-align="center">sessionKey</td>
    <td>String</td>
    <td>-</td>
    <td>イベントセッションID</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">touch</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td rowspan="4"></td>
    <td colspan="2">touches</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>タッチされているオブジェクトの配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>タッチを開始すると割り振られる、ユニーク（唯一）な識別番号。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >x</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたx座標。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>int</td>
    <td>-</td>
    <td>デバイスが持つ空間の左上を原点としたy座標</td>
  </tr>

</table>

