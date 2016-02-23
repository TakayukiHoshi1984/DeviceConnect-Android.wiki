
## 目次
|API|機能概要|
|:--|:--|
|[MediaStream Recording MediaRecorder API](#mediastream_mediarecorder)|スマートデバイスから使用可能なレコーダーの一覧を取得する。|
|[MediaStream Recording Take Photo API](#mediastream_takephoto)|スマートデバイスに対して写真撮影依頼を送る。|
|[MediaStream Recording Record API](#mediastream_record)|スマートデバイスに対して、動画撮影や音声録音の開始依頼を送る。MediaStreamRecording Stopされない場合は各デバイスが撮影できる最大時間まで撮影を行い、その後撮影を停止する。|
|[MediaStream Recording Pause API](#mediastream_pause)|スマートデバイスに対して動画撮影または音声録音の一時停止依頼を送る。|
|[MediaStream Recording Resume API](#mediastream_resume)|スマートデバイスに対して一時停止状態にある動画撮影または音声録音の再開依頼を送る。|
|[MediaStream Recording Stop API](#mediastream_stop)|スマートデバイスに対して動画撮影または音声録音の終了依頼を送る。|
|[MediaStream Recording MuteTrack API](#mediastream_mutetrack)|スマートデバイスに対して動画撮影や音声録音のミュート依頼を送る。ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュートされる。|
|[MediaStream Recording UnmuteTrack API](#mediastream_unmutetrack)|スマートデバイスに対して動画撮影や音声録音のミュート解除依頼を送る。ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュート解除される。|
|[MediaStream Recording Options API GET](#mediastream_options_get)|スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。|
|[MediaStream Recording Options API PUT](#mediastream_options_put)|スマートデバイスに対して、オプション(マイムタイプ、画像の横幅、画像の縦幅)を設定する。サポートされていないオプションが指定された場合には、エラーのレスポンスを返し、元々設定されていたオプションを維持する。|
|[MediaStream Recording Take a Picture Event API](#mediastream_onphoto_event)|スマートデバイスの写真撮影通知受信する。|
|[MediaStream Recording Preview API PUT](#mediastream_preview_put)|スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を開始する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。MotionJPEGとしてデータを取得する。|
|[MediaStream Recording Preview API DELETE](#mediastream_preview_delete)|スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を終了する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。|
|[MediaStream Recording Status Change Event API](#mediastream_change_event)|スマートデバイスで写真撮影、動画撮影または音声録音の状態が変化通知を受信する。|

## 機能概要
スマートデバイスによる写真撮影、動画録画または音声録音などの操作を行う。

## 参考API
http://www.w3.org/TR/2013/WD-mediastream-recording-20130205/

## 備考
W3Cではスマートデバイスの動画撮影または音声録音の開始、終了、一時停止、再開、ミュート、ミュート解除、エラー発生、警告発生の通知毎にイベント関数(onrecording、onstop、onpause、onresume、onmutetrack、onunmutetrack、onerror、onwarning)を用意しているが、これらの情報は動画撮影または音声録音の状態変化という一つのイベントにまとめる方が汎用的と考え、"MediaStream Recording Status Change Event API"を定義する。

## <a name="mediastream_mediarecorder">MediaStream Recording MediaRecorder API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording MediaRecorder API|2.0.0|同期I/F|

### 概要
スマートデバイスから使用可能なレコーダーの一覧を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|mediarecorder|

### レスポンス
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
    <td>org.deviceconnect.action.RESPONSE</td>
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
    <td>セッションID</td>
    <td colspan="3" text-align="center">requestCode</td>
    <td>int</td>
    <td>-</td>
    <td>リクエスト/レスポンスセッションID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>処理結果</td>
    <td colspan="3" text-align="center">result</td>
    <td>int</td>
    <td>-</td>
    <td>0:正常応答<br>0以外:異常応答</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>オブジェクト</td>
    <td colspan="3" text-align="center">recorder</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>カメラデータ(Bundle)の配列</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="15"></td>
    <td colspan="2">id</td>
    <td>String</td>
    <td>-</td>
    <td>カメラを識別するID</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">name</td>
    <td>String</td>
    <td>-</td>
    <td>カメラの名前</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">state</td>
    <td>String</td>
    <td>-</td>
    <td>"inactive": 停止中<br>"recording": レコーディング中<br>"paused": 一時停止中</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">imageWidth</td>
    <td>int</td>
    <td>○</td>
    <td>現在のレコーダーの横幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">imageHeight</td>
    <td>int</td>
    <td>○</td>
    <td>現在のレコーダーの縦幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">previewWidth</td>
    <td>int</td>
    <td>○</td>
    <td>現在のプレビューの横幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">previewHeight</td>
    <td>int</td>
    <td>○</td>
    <td>現在のプレビューの縦幅。単位はピクセル。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">previewMaxFrameRate</td>
    <td>double</td>
    <td>○</td>
    <td>現在のプレビューのフレームレートの最大値。単位はfps。録音の場合は省略可。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">audio</td>
    <td>Bundle</td>
    <td>○</td>
    <td>音声に関する情報。省略可。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="4"></td>
    <td>channels</td>
    <td>int</td>
    <td>-</td>
    <td>音声のチャンネル数。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>sampleRate</td>
    <td>int</td>
    <td>-</td>
    <td>音声のサンプルレート。単位はHz。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>sampleSize</td>
    <td>int</td>
    <td>-</td>
    <td>音声のサンプルサイズ。単位はビット。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>blockSize</td>
    <td>int</td>
    <td>-</td>
    <td>音声のブロックサイズ。単位はバイト。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">mimeType</td>
    <td>String</td>
    <td>-</td>
    <td>レコーダーのエンコードするタイプ。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td colspan="2">config</td>
    <td>String</td>
    <td>-</td>
    <td>カメラに設定がある場合には、ここに文字列としてデータが格納されている。</td>
  </tr>
</table>

## <a name="mediastream_takephoto">MediaStream Recording Take Photo API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Take Photo API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して写真撮影依頼を送る。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|takephoto|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|URI|uri|String|-|撮影を行った写真のContentProviderのURI。|
|Extra|ファイルパス|path|String|-|ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。|	

## <a name="mediastream_record">MediaStream Recording Record API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Record API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して、動画撮影や音声録音の開始依頼を送る。
MediaStreamRecording Stopされない場合は各デバイスが撮影できる最大時間まで撮影を行い、その後撮影を停止する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.POST|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|record|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|
|Extra|タイムスライス|timeslice|long|○|動画・音声入力などから得られた1フレームを新たに出力先メディアに書き出すまでの待ち時間。単位はミリ秒。1000/timesliceが出力メディアの固定フレームレート（フレーム/秒）に相当する。省略された場合には、デバイス毎の挙動でフレーム書き出しを行う。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
|Extra|URI|uri|String|-|撮影、録音を行ったファイルのContentProviderのURI|
|Extra|ファイルパス|path|String|-|ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。|

## <a name="mediastream_pause">MediaStream Recording Pause API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Pause API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影または音声録音の一時停止依頼を送る。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|pause|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_resume">MediaStream Recording Resume API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Resume API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して一時停止状態にある動画撮影または音声録音の再開依頼を送る。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|resume|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_stop">MediaStream Recording Stop API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Stop API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影または音声録音の終了依頼を送る。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|stop|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_mutetrack">MediaStream Recording MuteTrack API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording MuteTrack API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影や音声録音のミュート依頼を送る。
ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュートされる。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|mutetrack|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_unmutetrack">MediaStream Recording UnmuteTrack API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording UnmuteTrack API|2.0.0|同期I/F|

### 概要
スマートデバイスに対して動画撮影や音声録音のミュート解除依頼を送る。
ビデオとオーディオなどの複数トラックが含まれる撮影中メディアにおいては、オーディオトラックがミュート解除される。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|unmutetrack|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_options_get">MediaStream Recording Options API GET
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Options API|2.0.0|同期I/F|

### 概要
スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|options|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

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
    <td>リクエスト/レスポンスセッションID。</td>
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
    <td>撮影時の解像度</td>
    <td colspan="2" text-align="center">imageSizes</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>レコーダーのサポートする画像の解像度の一覧。録音の場合は省略可。プラグイン側でリサイズすることでサポートするサイズも含めてよい。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >width</td>
    <td>int</td>
    <td>-</td>
    <td>画像の横幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >height</td>
    <td>int</td>
    <td>-</td>
    <td>画像の縦幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>画像の縦幅</td>
    <td colspan="2" text-align="center">previewSizes</td>
    <td>Bundle[]</td>
    <td>○</td>
    <td>プレビューで利用可能な解像度の一覧。録音の場合、またはプレビューを提供しない場合は省略可。プラグイン側でリサイズすることでサポートするサイズも含めてよい。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="2"></td>
    <td >width</td>
    <td>int</td>
    <td>-</td>
    <td>画像の横幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td >height</td>
    <td>int</td>
    <td>-</td>
    <td>画像の縦幅。単位はピクセル。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>MIMEタイプ</td>
    <td colspan="2" text-align="center">mimeType</td>
    <td>String[]</td>
    <td>-</td>
    <td>動画録画・音声録音するときのエンコードするタイプの一覧</td>
  </tr>

</table>

## <a name="mediastream_options_put">MediaStream Recroding Options API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Options API|2.0.0|同期I/F|

### 概要
スマートデバイスからサポートしている写真撮影、動画撮影や音声録音のオプションを取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver (ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|mediastream_recording|
|Extra|取得対象属性|attribute|String|-|options|
|Extra|ターゲット|target|String|○|撮影するカメラを識別するID。|
|Extra|撮影時の横幅|imageWidth|int|○|単位はピクセル。imageHeightを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|Extra|撮影時の縦幅|imageHeight|int|○|単位はピクセル。imageWidthを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|Extra|プレビュー時の横幅|previewWidth|int|○|単位はピクセル。previewHeightを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|Extra|プレビュー時の縦幅|previewHeight|int|○|単位はピクセル。previewWidthを指定するときは省略不可。Options API GETで返された値以外を指定した場合はパラメータエラー。|
|Extra|プレビュー時の最大フレームレート|previewMaxFrameRate|double|○|単位はfps。範囲は0.0より大きい小数値。|
|Extra|MIMEタイプ|mimeType|String|-|動画録画・音声録音するときのエンコードするタイプ|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="mediastream_onphoto_event">MediaStream Recording Take a Picture Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Take a Picture Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスの写真撮影を通知するためのイベントです。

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
    <td>mediastream_recording</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onphoto</td>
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
    <td colspan="2" text-align="center">photo</td>
    <td>Bundle</td>
    <td>-</td>
    <td>写真データ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ファイルパス</td>
    <td rowspan=2></td>
    <td >path</td>
    <td>String</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>String</td>
    <td>-</td>
    <td>レコードが開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
</table>

## <a name="mediastream_preview_put">MediaStream Recording Preview API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Preview API PUT|2.0.0|同期I/F(イベントI/F)|

### 概要
スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を開始する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。MotionJPEGでデータを受信する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|API名|
|Extra|プロファイル|profile|String|-|mediastream_recording|
|Extra|アトリビュート|attribute|String|-|preview|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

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
    <td>リクエスト/レスポンスセッションID。</td>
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
    <td>画像URI</td>
    <td colspan="2" text-align="center">uri</td>
    <td>String</td>
    <td>-</td>
    <td>MotionJPEGのURI。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>撮影時の解像度</td>
    <td colspan="2" text-align="center">audio</td>
    <td>Bundle</td>
    <td>○</td>
    <td>音声配信に関する情報。音声のみの配信をサポートしない場合は省略可。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td></td>
    <td>uri</td>
    <td>String</td>
    <td>-</td>
    <td>音声配信URI。</td>
  </tr>
</table>

## <a name="mediastream_preview_delete">MediaStream Recording Preview API DELETE
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Preview API DELETE|2.0.0|同期I/F(イベントI/F)|

### 概要
スマートデバイスでの動画撮影中に、動画のプレビュー画像を受信を終了する。このイベント通知を行うタイミングに規定は無く、デバイスプラグインの実装依存とする。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|Receiver名|receiver|ComponentName|-|レスポンス返却先Receiver(ComponentName)|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|サービスID|serviceId|String|-|取得対象デバイス|
|Extra|API名|api|String|-|API名|
|Extra|プロファイル|profile|String|-|mediastream_recording|
|Extra|アトリビュート|attribute|String|-|preview|
|Extra|ターゲット|target|String|○|レコーダーを識別するID。省略された場合にはデフォルトのレコーダーを使用する。デバイスが音声・動画の両方のレコーダーをサポートする場合、どちらのレコーダーが使用されるかどうかはデバイスプラグイン依存とする。|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|レスポンス送信先Receiver|
|Extra|セッションID|requestCode|int|-|リクエスト/レスポンスセッションID|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|




## <a name="mediastream_change_event">MediaStream Recording Status Change Event API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|MediaStream Recording Status Change Event API|2.0.0|非同期I/F(イベントI/F)|

### 概要
スマートデバイスで写真撮影、動画撮影または音声録音の状態変化通知を受信する。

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
    <td>int</td>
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
    <td>mediastream_recording</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>コールバック名</td>
    <td colspan="2" text-align="center">attribute</td>
    <td>String</td>
    <td>-</td>
    <td>onrecordingchange</td>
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
    <td colspan="2" text-align="center">media</td>
    <td>Bundle</td>
    <td>-</td>
    <td>メディアデータ(Bundle)</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>状態</td>
    <td rowspan=4></td>
    <td >status</td>
    <td>String</td>
    <td>-</td>
    <td>状態を識別する文字列。動画撮影、音声録音の状態を表す。<br>"recording" : 開始<br>"stop" : 終了<br>"pause" : 一時停止<br>"resume" : 再開<br>"mutetrack" : ミュート<br>"unmutetrack" : ミュート解除<br>"error" : エラー発生<br>"warning" : 警告発生</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>ファイルパス</td>
    <td >path</td>
    <td>String</td>
    <td>-</td>
    <td>ファイルが存在するパス。ルートはデバイスプラグインごとに違う。File APIで使用可能。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>MIMEタイプ</td>
    <td >mimeType</td>
    <td>String</td>
    <td>-</td>
    <td>録画・録音が開始されたメディアのマイムタイプ。このタイプで、動画、音声などを識別する。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>エラーメッセージ</td>
    <td >errorMessage</td>
    <td>String</td>
    <td>○</td>
    <td>エラー、警告内容を伝える文字列。状態が error、warning の時のみ付加される。</td>
  </tr>
</table>