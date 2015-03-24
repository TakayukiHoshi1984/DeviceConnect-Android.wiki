
## 目次
|API|機能概要|
|:--|:--|
|[Service Information API](#serviceinformation)|デバイスのサポートしているプロファイル一覧、ネットワークへの接続状態を取得する。|

## 機能概要
スマートフォンまたは周辺機器についての情報を提供するAPI。

## 参考API
なし

## <a name="serviceinformation">Service Information API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Service Information API|2.0.0|同期I/F|

### 概要
スマートフォンまたは周辺機器についての情報を提供するAPI。
サポートするプロファイル一覧、ネットワークへの接続状態を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|サービスID|serviceId|String|-|取得対象スマートデバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|serviceinformation|

### レスポンス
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
    <td>org.deviceconnect.action.RESPONSE</td>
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
    <td>セッションID</td>
    <td colspan="2" text-align="center">requestCode</td>
    <td>int</td>
    <td>-</td>
    <td>リクエスト/レスポンスセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>処理結果</td>
    <td colspan="2" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="2" text-align="center">connect</td>
    <td>Bundle</td>
    <td>-</td>
    <td>デバイスプラグインの接続状態。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="4"></td>
    <td >wifi</td>
    <td>boolean</td>
    <td>-</td>
    <td>WiFiの接続状態。 WiFiを提供できない場合は無し。<br>false:OFF<br>true:ON</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >bluetooth</td>
    <td>boolean</td>
    <td>-</td>
    <td>Bluetoothの接続状態。Bluetoothが提供できない場合は無し。<br>false:OFF<br>true:ON</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >nfc</td>
    <td>boolean</td>
    <td>-</td>
    <td>NFCの接続状態。NFCが提供できない場合は無し。<br>false:OFF<br>true:ON</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >ble</td>
    <td>boolean</td>
    <td>-</td>
    <td>BLEの接続状態。BLEが提供できない場合は無し。<br>false:OFF<br>true:ON</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サポートプロファイルリスト</td>
    <td colspan="2" text-align="center">supports</td>
    <td>String[]</td>
    <td>-</td>
    <td>サポートしているプロファイル名の配列。</td>
  </tr>
</table>
