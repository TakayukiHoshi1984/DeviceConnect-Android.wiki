## 目次
|API|機能概要|
|:--|:--|
|[Health HeartRate API](#health_heartrate)|デバイスの心拍数計測イベントを通知する。|


## 機能概要
デバイスのHealth関連のイベントを通知するための機能。

## 参考API
* [https://www.bluetooth.org/en-us/specification/assigned-doubles/health-device-profile](https://www.bluetooth.org/en-us/specification/assigned-doubles/health-device-profile)
* [http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-device-webapi-v1-0](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-device-webapi-v1-0)


## <a name="health_heartrate">Health HeartRate API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Health HeartRate API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスの心拍数計測イベントを通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/health/heart|application/json|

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
    <td >ComponentName</td>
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
    <td>health</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="3" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>heart</td>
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

    <td>心拍数計測結果</td>
    <td colspan="3" text-align="center">heart</td>
    <td>object</td>
    <td>-</td>
    <td>検出値、検出したデバイスの情報を取得する。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td >心拍数オブジェクト</td>
    <td rowspan="50"></td>
    <td colspan="2">rate</td>
    <td>object</td>
    <td>-</td>
    <td>心拍数の情報を持つ。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数</td>
    <td rowspan="8"></td>
    <td >value</td>
    <td>double</td>
    <td>-</td>
    <td>心拍数</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数のMDER Float値</td>
    <td >mderFloat</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスによって測定された心拍数を、16進数のMDER Float値で表している。取得できない場合は-1の16進数文字列を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数のタイプ</td>
    <td >type</td>
    <td>String</td>
    <td>-</td>
    <td>この値が「heart rate」であることを表す文字列を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数のオブジェクトのタイプのコード</td>
    <td >typeCode</td>
    <td>String</td>
    <td>-</td>
    <td>「147842」という「heart rate」を意味するコードを返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数の単位</td>
    <td >unit</td>
    <td>String</td>
    <td>-</td>
    <td>「beat per min」のように人間がわかるように単位を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数の単位コード</td>
    <td >unitCode</td>
    <td>String</td>
    <td>-</td>
    <td>「264864」という「beat per min」を意味するコードを返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数のタイムスタンプ</td>
    <td >timeStamp</td>
    <td>long</td>
    <td>-</td>
    <td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>心拍数のタイムスタンプ文字列</td>
    <td >timeStampString</td>
    <td>String</td>
    <td>-</td>
    <td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td>
  </tr>

  <!-- RRI -->
   <tr>
    <td>Extra</td>

    <td >RR間隔オブジェクト</td>
    <td colspan="2">rr</td>
    <td>object</td>
    <td>○</td>
    <td>RR間隔値の情報を持つ。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔値</td>
    <td rowspan="8"></td>
    <td >value</td>
    <td>double</td>
    <td>○</td>
    <td>ターゲットデバイスで測定したRR間隔を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔のMDER Float値</td>
    <td >mderFloat</td>
    <td>String</td>
    <td>○</td>
    <td>RR間隔値のMDERFloat値を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔のタイプ</td>
    <td >type</td>
    <td>String</td>
    <td>○</td>
    <td>RR間隔を表す「RR interval」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔のオブジェクトのタイプのコード</td>
    <td >typeCode</td>
    <td>String</td>
    <td>○</td>
    <td>RR間隔を表す「147240」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔の単位</td>
    <td >unit</td>
    <td>String</td>
    <td>○</td>
    <td>RR間隔の単位を表す「ms」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔の単位コード</td>
    <td >unitCode</td>
    <td>String</td>
    <td>○</td>
    <td>RR間隔の単位であるmsを表す「264338」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔のタイムスタンプ</td>
    <td >timeStamp</td>
    <td>long</td>
    <td>○</td>
    <td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>RR間隔のタイムスタンプ文字列</td>
    <td >timeStampString</td>
    <td>String</td>
    <td>○</td>
    <td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td>
  </tr>
  
    <!-- EnergyExtended -->
   <tr>
    <td>Extra</td>

    <td >消費エネルギーオブジェクト</td>
    <td colspan="2">energy</td>
    <td>object</td>
    <td>○</td>
    <td>消費エネルギーの情報を持つ。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>消費エネルギー</td>
    <td rowspan="8"></td>
    <td >value</td>
    <td>double</td>
    <td>○</td>
    <td>ターゲットデバイスで測定した消費エネルギー値を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>消費エネルギーのMDER Float値</td>
    <td >mderFloat</td>
    <td>String</td>
    <td>○</td>
    <td>消費エネルギー値のMDERFloat値を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>消費エネルギーのタイプ</td>
    <td >type</td>
    <td>String</td>
    <td>○</td>
    <td>消費エネルギー値を表す「energy expended」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>消費エネルギーのタイプコード</td>
    <td >typeCode</td>
    <td>String</td>
    <td>○</td>
    <td>消費エネルギー値を表す「119」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>消費エネルギーの単位</td>
    <td >unit</td>
    <td>String</td>
    <td>○</td>
    <td>消費エネルギー値の単位を表す「Calories」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>消費エネルギーの単位コード</td>
    <td >unitCode</td>
    <td>String</td>
    <td>○</td>
    <td>消費エネルギー値の単位であるCaloriesを表す「6784」を返す。取得できない場合は、空文字を返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>消費エネルギーのタイムスタンプ</td>
    <td >timeStamp</td>
    <td>long</td>
    <td>○</td>
    <td>測定が行われた測定時間。ミリ秒の UNIXタイムスタンプで返す。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>消費エネルギーのタイムスタンプ文字列</td>
    <td >timeStampString</td>
    <td>String</td>
    <td>○</td>
    <td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td>
  </tr>
    
    <!-- Device -->
   <tr>
    <td>Extra</td>

    <td >デバイスオブジェクト</td>
    <td colspan="2">device</td>
    <td>object</td>
    <td>-</td>
    <td>健康機器の情報を持つ。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>プロダクト名</td>
    <td rowspan="11"></td>
    <td >productName</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスの製品名。取得できない時は任意のアルゴリズムでデバイス名を生成。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>メーカ名</td>
    <td >manufacturerName</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのメーカ名。取得できない場合は空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>モデルの番号</td>
    <td >modeldouble</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのモデル番号。取得できない場合は空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>ファームウェアリビジョン</td>
    <td >firmwareRevision</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのファームウェアリビジョン。取得できない場合は空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>シリアルナンバー</td>
    <td >serialdouble</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのシリアル番号。取得できない場合は空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>ソフトウェアリビジョン</td>
    <td >softwareRevision</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのソフトウェアリビジョン。取得できない場合は空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>ハードウェアリビジョン</td>
    <td >hardwareRevision</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのハードウェアリビジョン。取得できない場合は、空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>パートナンバー</td>
    <td >partdouble</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのパート番号。取得できない場合は、空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>プロトコルリビジョン</td>
    <td >protocolRevision</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのプロトコルリビジョン。取得できない場合は、空文字を指定。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>システムID</td>
    <td >systemId</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスのシステムID。16進数。取得できない場合は「0x0」。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>バッテリーレベル</td>
    <td >batteryLevel</td>
    <td>double</td>
    <td>-</td>
    <td>ターゲットデバイスのバッテリーレベル。取得できない場合は-1.0を返す。<br>0.0〜1.0</td>
  </tr>
</table>
