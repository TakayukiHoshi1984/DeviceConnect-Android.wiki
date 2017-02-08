## 目次
|API|機能概要|
|:--|:--|
|[Pose Estimation API](#PoseEstimation)|デバイスの姿勢推定計測イベントを通知する。|


## 機能概要
デバイスの姿勢推定のイベントを通知するための機能。

## 参考API
### HitoeSDK
https://dev.smt.docomo.ne.jp/?p=docs.api.page&api_name=iot_control&p_name=sdk#tag01

## <a name="PoseEstimation">Pose Estimation API</a>
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Pose Estimation API|2.0.0|非同期I/F(イベントI/F)|

### 概要
デバイスの姿勢推定計測イベントを通知する。

### イベント情報
|イベント名|Content-Type|
|:--|:--|
|/gotapi/poseEstimation/onPoseEstimation|application/json|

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
    <td >ComponentName</td>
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
    <td>poseEstimation</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onPoseEstimation</td>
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

    <td>PoseEstimationオブジェクト</td>
    <td colspan="2" text-align="center">pose</td>
    <td>object</td>
    <td>-</td>
    <td>検出値、検出したデバイスの情報を取得する。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>姿勢状態</td>
    <td rowspan="50"></td>
    <td >state</td>
    <td>String</td>
    <td>-</td>
    <td>ターゲットデバイスによって測定された姿勢状態を返す。<br>
    <ul>
    <li>Forward:前屈</li>
    <li>Backward:後屈</li>
    <li>Rightside:右傾き</li>
    <li>Leftside:左傾き</li>
    <li>FaceUp:仰向け</li>
    <li>FaceLeft:左向き</li>
    <li>FaceDown:うつ伏せ</li>
    <li>FaceRight:右向き</li>
    <li>Standing:直立</li>
    </ul>
    </td>
  </tr>
    <tr>
    <td>Extra</td>

    <td>姿勢推定のタイムスタンプ</td>
    <td >timeStamp</td>
    <td>long</td>
    <td>-</td>
    <td>測定が行われた測定時間。ミリ秒のUnixタイムスタンプで返す。</td>
  </tr>
  <tr>
    <td>Extra</td>

    <td>姿勢推定のタイムスタンプ文字列</td>
    <td >timeStampString</td>
    <td>String</td>
    <td>-</td>
    <td>タイムスタンプと同じタイムスタンプを「YYYYMMDDHHMMSS.sss+/-HHMM」の形式で返す。</td>
  </tr>

</table>
