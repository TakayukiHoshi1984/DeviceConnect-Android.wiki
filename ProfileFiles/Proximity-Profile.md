
## 目次
|API|機能概要|
|:--|:--|
|[Proximity Device Event API](#proximity_device)|スマートデバイスの近接センサーの物の検知を通知する。スマートデバイスの近接センサーの情報を近接距離最小/最大値の範囲で連続的にイベント発行する。|
|[Proximity User Event API](#proximity_user)|スマートデバイスの近接センサーのユーザ検知を通知する。ユーザ検知とは、例えば通話時にスマートフォンの画面を耳元に近接させた場合等に発生する。|

## 機能概要
スマートデバイスの近接センサーの物/人の検知を通知するAPI。

## 参考API
http://www.w3.org/TR/2013/CR-proximity-20131001/

## <a name="proximity_device">Proximity Device Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Proximity Device Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスの近接センサーの物の検知を通知する。
スマートデバイスの近接センサーの情報を近接距離最小/最大値の範囲で連続的にイベント発行する。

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
    <td>proximity</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ondeviceproximity</td>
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
    <td colspan="2" text-align="center">proximity</td>
    <td>Bundle</td>
    <td>-</td>
    <td>近接センサーデータ</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>近接距離</td>
    <td rowspan=5></td>
    <td >value</td>
    <td>double</td>
    <td>-</td>
    <td>cm単位の距離。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>近接距離最小値</td>
    <td >min</td>
    <td>double</td>
    <td>-</td>
    <td>cm単位の距離。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>近接距離最大値</td>
    <td >max</td>
    <td>double</td>
    <td>-</td>
    <td>cm単位の距離。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>閾値</td>
    <td >threshold</td>
    <td>double</td>
    <td>-</td>
    <td>cm単位の距離の閾値。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>距離識別子</td>
    <td >range</td>
    <td>String</td>
    <td>-</td>
    <td>距離に応じた文字列。IMMEDIATE,NEAR,FAR,UNKNOWN</td>
  </tr>
</table>

## <a name="proximity_user">Proximity User Event API

|インターフェース名称|Version|種別|
|:--|:--|:--|
|Proximity User Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスの近接センサーのユーザ検知を通知する。
ユーザ検知とは、例えば通話時にスマートフォンの画面を耳元に近接させた場合等に発生する。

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
    <td>Component</td>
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
    <td>proximity</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onuserproximity</td>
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
    <td colspan="2" text-align="center">proximity</td>
    <td>Bundle</td>
    <td>-</td>
    <td>近接センサーデータ</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td></td>
    <td >near</td>
    <td>boolean</td>
    <td>-</td>
    <td>ユーザがデバイスに近接しているかどうか。<br>true: 近接している<br>false: 近接していない</td>
  </tr>

</table>
