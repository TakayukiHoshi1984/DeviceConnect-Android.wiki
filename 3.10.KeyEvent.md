## 目次
|API|機能概要|
|:--|:--|
|[Key Down Event API](#key_down)|デバイスのキーが押されたことを通知する。|
|[Key Up Event API](#key_up)|デバイスのキーが離されたことを通知する。|

## 機能概要
デバイスのキーイベントが操作されたことを通知する機能。

## 参考API
なし


## <a name="key_down">Key Down Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Key Down Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスのキーが押されたことを通知する。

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
    <td>keyevent</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>ondown</td>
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
    <td colspan="2" text-align="center">keyevent</td>
    <td>Bundle</td>
    <td>-</td>
    <td>KeyEvent(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>押されたKeyのID。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >config</td>
    <td>String</td>
    <td>○</td>
    <td>押されたKeyのConfig</td>
  </tr>

</table>

## <a name="key_up">Key Up Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Key Up Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスのキーが話されたことを通知する。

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
    <td>keyevent</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onup</td>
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
    <td colspan="2" text-align="center">keyevent</td>
    <td>Bundle</td>
    <td>-</td>
    <td>KeyEvent(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >id</td>
    <td>int</td>
    <td>-</td>
    <td>押されたKeyのID。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >config</td>
    <td>String</td>
    <td>○</td>
    <td>押されたKeyのConfig</td>
  </tr>

</table>