

## 目次
|API|機能概要|
|:--|:--|
|[DeviceOrientation Event API](#device_orientation)|スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を受信する。スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。|

## 機能概要
スマートデバイスからのセンサー操作機能を提供するAPI。

## 参考API
http://dev.w3.org/geo/api/spec-source-orientation.html

## <a name="device_orientation">DeviceOrientation Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|DeviceOrientation Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスが検知した加速度や重力込みの加速度（加速度センサー）、そして角速度（ジャイロセンサー）を受信する。
スマートデバイスでサポートしていないパラメータがある場合には、そのパラメータを省略する。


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
    <td>deviceorientation</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ondeviceorientation</td>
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
    <td colspan="3" text-align="center">orientation</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td rowspan="13"></td>
    <td colspan="2">acceleration</td>
    <td>Bundle</td>
    <td>○</td>
    <td>加速度のオブジェクト</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >x</td>
    <td>double</td>
    <td>○</td>
    <td>x軸方向への加速度<br>（m/s^2）</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>double</td>
    <td>○</td>
    <td>y軸方向への加速度<br>（m/s^2）</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >z</td>
    <td>double</td>
    <td>○</td>
    <td>z軸方向への加速度<br>（m/s^2）</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td colspan="2">accelerationIncludingGravity</td>
    <td>Bundle</td>
    <td>○</td>
    <td>重力込みの加速度のオブジェクト</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >x</td>
    <td>double</td>
    <td>○</td>
    <td>x軸方向への重力込みの加速度<br>（m/s^2）</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >y</td>
    <td>double</td>
    <td>○</td>
    <td>y軸方向への重力込みの加速度<br>（m/s^2）</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >z</td>
    <td>double</td>
    <td>○</td>
    <td>z軸方向への重力込みの加速度<br>（m/s^2）</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td >オブジェクト</td>
    <td colspan="2">rotationRate</td>
    <td>Bundle</td>
    <td>○</td>
    <td>角速度のオブジェクト</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="3"></td>
    <td >alpha</td>
    <td>double</td>
    <td>○</td>
    <td>z軸回りの角速度<br>(degree/s)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >beta</td>
    <td>double</td>
    <td>○</td>
    <td>x軸回りの角速度<br>(degree/s)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >gamma</td>
    <td>double</td>
    <td>○</td>
    <td>y軸回りの角速度<br>(degree/s)</td>
  </tr>

  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2" text-align="center">interval</td>
    <td>long</td>
    <td>-</td>
    <td>インターバル<br>(単位: ミリ秒)</td>
  </tr>
</table>
