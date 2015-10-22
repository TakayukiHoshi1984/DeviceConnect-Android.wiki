
## 目次
|API|機能概要|
|:--|:--|
|[System API](#system_api)|スマートフォンのシステム情報を提供するAPI Device Connect ManagerのバージョンやサポートするAPI一覧、インストールされているデバイスプラグイン一覧などのアプリケーション情報を取得する。|
|[Device System Wakeup API](#system_device_wakeup)|デバイスプラグインの機能を有効にする。デバイスプラグインによっては、設定画面が起動してデバイスとの接続を行う。|
|[System Events Unregister API](#system_events_unregister)|指定されたセッションキーに紐づくイベントを一挙に解除する。|
|[System Show Keyword API](#system_keyword)|Device Connect Managerに対し、ユーザーが登録したキーワードの表示要求をする。|

## 機能概要
スマートフォンまたは周辺機器（デバイスプラグイン）のシステム情報を提供するAPI。

## 参考API
なし

## <a name="system_api">System API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|System API|2.0.0|同期I/F|

### 概要
スマートフォンのシステム情報を提供するAPI。
Device Connect ManagerのバージョンやサポートするAPI一覧、インストールされているデバイスプラグイン一覧などのアプリケーション情報を取得する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.GET|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|system|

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
    <td>ComponentName</td>
    <td>-</td>
    <td>org.deviceconnect.action.RESPONSE</td>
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
    <td>バージョン</td>
    <td colspan="2" text-align="center">version</td>
    <td>String</td>
    <td>-</td>
    <td>Device Connect Manager バージョンの文字列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>サポートプロファイルリスト</td>
    <td colspan="2" text-align="center">supports</td>
    <td>String[]</td>
    <td>-</td>
    <td>サポートしているI/Fのプロファイル名一覧を格納する。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>プラグイン一覧</td>
    <td colspan="2" text-align="center">plugins</td>
    <td>Bundle[]</td>
    <td>-</td>
    <td>サポートしているプラグインの一覧を格納する。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td rowspan="5"></td>
    <td>id</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスプラグインを識別するID。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>name</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスプラグイン名。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>version</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスプラグインのバージョン名。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>supports</td>
    <td>String[]</td>
    <td>-</td>
    <td>デバイスプラグインのサポートするプロファイル名の配列。</td>
  </tr>
  <tr>
    <td>Extra</td>
    <td>属性値</td>
    <td>packageName</td>
    <td>String</td>
    <td>-</td>
    <td>デバイスプラグインのAndroidアプリケーションとしてのパッケージ名。</td>
  </tr>

</table>

## <a name="system_device_wakeup">Device System WakeUp API PUT
|インターフェース名称|Version|種別|
|:--|:--|:--|
|Device System WakeUp API|2.0.0|同期I/F|

### 概要
デバイスプラグインの機能を有効にする。
デバイスプラグインによっては、設定画面が起動してデバイスとの接続を行う。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|プラグインID|pluginId|String|-|取得対象デバイスプラグイン|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|system|
|Extra|インターフェース名|interface|String|-|device|
|Extra|取得対象属性|attribute|String|-|wakeup|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|

## <a name="system_events_unregister">System Events Unregister API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|System Event Unregister API|2.0.0|同期I/F|

### 概要
指定されたセッションキーに紐づくイベントを一挙に解除する。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.DELETE|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|system|
|Extra|取得対象属性|attribute|String|-|events|
|Extra|セッションキー|sessionKey|String|-|イベントセッションID|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|


## <a name="system_keyword">System Show Keyword API
|インターフェース名称|Version|種別|
|:--|:--|:--|
|System Show Keyword API|2.0.0|同期I/F|

### 概要
Device Connect Managerに対し、ユーザーが登録したキーワードの表示要求をする。

### リクエスト
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.PUT|
|Component|呼び出し先Receiver名|-|ComponentName|-|リクエスト送信先Receiver|
|Extra|API名|api|String|-|gotapi|
|Extra|プロファイル名|profile|String|-|system|
|Extra|取得対象属性|attribute|String|-|keyword|

### レスポンス
|Intent|論理名|物理名|データ型|省略|設定値|
|:--|:--|:--|:--|:--|:--|
|Action|操作内容|-|String|-|org.deviceconnect.action.RESPONSE|
|Component|呼び出し先Receiver名|-|ComponentName|-|レスポンス送信先Receiver|
|Extra|処理結果|result|int|-|0:正常応答<br>0以外:異常応答|
