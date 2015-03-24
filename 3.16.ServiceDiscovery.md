
## 目次
|API|機能概要|
|:--|:--|
|[Service Discovery API](#network_service_discovery)|スマートデバイスの検索を行う。|
|[Service Discovery Status Change  Event API](#network_service_discovery_event)|スマートデバイスの接続状態変更通知を受領する。|

## 機能概要
スマートデバイス検索機能を提供するAPI。

## 参考API
http://www.w3.org/TR/2013/WD-discovery-api-20130924/

## 備考
W3Cではスマートデバイス検知の開始、終了毎にイベント関数(onservicefound、onservicelost)を用意しているが、Device Connectではイベント通知を受け取るのにイベント登録を行う必要があるため、一つのAPIとしてまとめる方がより汎用的と考え、"Service Discovery Status Change Event API"を定義する。

## <a name="network_service_discovery">Service Discovery API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Service Discovery API|2.0.0|同期I/F|

### 概要
スマートデバイス検索機能を提供するAPI。
Device Connect Managerに接続されているスマートデバイス一覧を取得する。
取得できる情報には、スマートデバイスへの接続するネットワーク、オンライン状態やデバイス固有のコンフィグ情報が格納されている。




### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|API名|api|String|-|gotapi|	
|Extra|プロファイル名|profile|String|-|servicediscovery|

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
    <td colspan="2" text-align="center">services</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>デバイスデータ(Bundle)の配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="5"></td>
    <td >id</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスを識別するID。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >name</td>
    <td>String</td>
    <td>-</td>
    <td>デバイス名。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >type</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスへの接続するネットワークを示す。<br>WiFi<br>BLE<br>NFC<br>Bluetooth</td>
  </tr>
  <tr>
    <td>属性値</td>
    <td >state</td>
    <td>boolean</td>
    <td>-</td>
    <td>デバイスの接続状態を示す<br>true: 接続可能<br>false: 接続不可能</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >online</td>
    <td>boolean</td>
    <td>-</td>
    <td>デバイスのオンライン状態を示す<br>true: オンライン<br>false: オフライン</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >config</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>

## <a name="network_service_discovery_event">Service Discovery Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Service Discovery Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
Device Connect Managerが接続できる周辺機器と接続を開始または解除したことを、イベントプラグインまたは周辺機器に通知するためのイベントです。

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
    <td>servicediscovery</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onservicechange</td>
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
    <td colspan="3" text-align="center">networkService</td>
    <td>Bundle</td>
    <td>-</td>
    <td>イベントの内容を保持するオブジェクト(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td rowspan="7"></td>
    <td colspan="2" text-align="center">services</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>デバイスデータ(Bundle)の配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="6"></td>
    <td >id</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスを識別するID。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >name</td>
    <td>String</td>
    <td>-</td>
    <td>デバイス名。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >type</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスへの接続するネットワークを示す。<br>WiFi<br>BLE<br>NFC<br>Bluetooth</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >online</td>
    <td>boolean</td>
    <td>-</td>
    <td>デバイスのオンライン状態を示す<br>true: オンライン<br>false: オフライン</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >config</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>