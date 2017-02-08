
## 目次
|API|機能概要|
|:--|:--|
|[Magnetometer Event API](#magnetometer)|磁力センサー値を通知する。|
|[Dice Event API](#dice)|ダイスの目を通知する。|

## 機能概要
 Dice+が搭載しているいくつかのセンサー検知を通知するAPI。

## 参考API
なし

## <a name="magnetometer"> Magnetometer Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Magnetometer Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
磁力センサー値を通知する。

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
    <td>dice</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>インタフェース名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>magnetometer</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onmagnetometer</td>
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
    <td colspan="2" text-align="center">magnetometer</td>
    <td>Bundle</td>
    <td>-</td>
    <td>磁力センサーオブジェクト</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>マイクロテスラのX軸の値</td>
    <td rowspan=5></td>
    <td >x</td>
    <td>double</td>
    <td>-</td>
    <td>マイクロテスラのX軸の値<br>(単位:μT)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>マイクロテスラのY軸の値</td>
    <td >y</td>
    <td>double</td>
    <td>-</td>
    <td>マイクロテスラのY軸の値<br>(単位:μT)</td>
  </tr>
  <tr>
      <td>Extra</td>
    <td>マイクロテスラのZ軸の値</td>
    <td >z</td>
    <td>double</td>
    <td>-</td>
    <td>マイクロテスラのZ軸の値<br>(単位:μT)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>フィルタタイプ</td>
    <td >filter</td>
    <td>double</td>
    <td>-</td>
    <td>この磁力計の読み出しのためのフィルタタイプ<br>1:RawFilter<br>2:LowPassFilter</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>インターバル</td>
    <td >interval</td>
    <td>double</td>
    <td>-</td>
    <td>計測のインターバル<br>(単位: ミリ秒)</td>
  </tr>
</table>



## <a name="dice">Dice Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Dice Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
ダイスの目を通知する。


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
    <td>dice</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ondice</td>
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
    <td colspan="2" text-align="center">dice</td>
    <td>Bundle</td>
    <td>-</td>
    <td>ダイスオブジェクト</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ダイスの目</td>
    <td rowspan=1></td>
    <td >pip</td>
    <td>int</td>
    <td>-</td>
    <td>ダイスの目</td>
  </tr>

</table>


