## 目次
* [1\. はじめに](#section1)
 * [1\.1\. サンプル](#section1_1)
 * [1\.2\. デバイスプラグインの内部構成](#section1_2)
* [2\. 準備](#section2)
 * [2\.1\. 開発環境](#section2_1)
 * [2\.2\. サポートするAPIの決定](#section2_2)
* [3\. 実装](#section3)
 * [3\.1\. APIリクエスト受信部](#section3_1)
 * [3\.2\. サービス](#section3_2)
 * [3\.3\. プロファイル](#section3_3)
 * [3\.4\. API](#section3_4)

## <a name="section1">1\. はじめに</a>

ここでは、Device Connect デバイスプラグインSDK v1.1.0を使用したDevice Connectデバイスプラグインの開発方法について説明します。

なお、下記に関する知識のある読者を対象とし、これらの解説は省略します。

* Java
* Android フレームワーク
* Android Studio

### <a name="section1_1">1\.1\. サンプル</a>
デバイスプラグインのサンプル実装を下記のリンクからダウンロードできます。

<a href="DevicePluginManual/DevicePluginManual110/MyDevicePlugin.zip">MyDevicePlugin.zip</a>

### <a name="section1_2">1\.2\. デバイスプラグインの内部構成</a>
<img src="DevicePluginManual/DevicePluginManual110/plugin-internal-structure.png" border="0" width="175" alt="デバイスプラグインの内部構造" />

デバイスプラグインSDK v1.1.0によって実装するデバイスプラグインは、v1.0.0とは異なりAPIリクエスト受信部、サービス、プロファイル、APIの実装によって構成されます。

デバイスプラグインはアプリケーションに対して外部デバイスにアクセスするためのエンドポイントを提供します。これを「サービス」と呼びます。複数のデバイスと接続可能とする場合は、デバイスプラグインはデバイスごとに別のサービスを作成します。（注: AndroidフレームワークのServiceクラスとは異なる概念です。）

1つのサービス実装は1つ以上のプロファイル実装をもち、さらに1つのプロファイル実装は1つ以上のAPI実装をもつ、というツリー構造となっています。

以上の内部構成を実装する方法については、以降の章で説明します。


## <a name="section2">2\. 準備</a>

### <a name="section2_1">2\.1\. 開発環境</a>
<a href="https://developer.android.com/studio/index.html?hl=ja">Android Studio</a> をインストールします。

注: 本記事作成時のバージョンは 2.2.1 です。今後のバージョンアップによって、本記事の内容との不整合が出る可能性があります。予めご了承ください。

### <a name="section2_2">2\.2\. サポートするAPIの決定</a>
開発にあたって、デバイスプラグインからアプリケーションに対して、どのようなAPIを提供するかを決めます。

サンプルでは、下記の２つのAPIをアプリケーションに提供します。

・Notification API<br>
　Device Connect上で定義されているNotification APIを実装します。
　本サンプルでは、Android端末の通知領域に通知を表示します。

・Toast API<br>
　サンプルの独自API。Android端末の画面上にトーストを表示します。

## <a name="section3">3\. 実装</a>

### <a name="section3_1">3\.1\. APIリクエスト受信部</a>
アプリケーションの送信したAPIリクエストは、Device Connect Managerによって、Intentという形式で通知されます。

よって、APIリクエストを受信するためには、プラグイン側でBroacastReceiverを実装する必要があります。具体的には、SDKの提供するDConnectMessageServiceProviderクラスを拡張してください。サンプルでは、MyMessageServiceProviderクラスとして実装しています。

また、上記で受信したAPIリクエストは、バックグラウンドで処理されます。その処理部を実装する際は、SDKの提供するDConnectMessageServiceを拡張してください。

サンプルでは、MyMessageServiceクラスとして実装しています。

### <a name="section3_2">3\.2\. サービス</a>
デバイスプラグイン上のサービスはDConnectServiceクラスを拡張することで実装してください。サンプルでは、MyServiceクラスとして実装しています。

プロファイルをサービスに登録するには、DConnectService#addProfile(DConnectProfile)メソッドを使用します。

### <a name="section3_3">3\.3\. プロファイル</a>
標準プロファイル（Device Connect上で定義済みのプロファイル）を実装する場合は、各プロファイルについてSDKから提供してクラスを拡張してください。サンプルでは、NotificationProfileを拡張し、MyNotificationProfileクラスとして実装しています。

独自プロファイルの場合は、DConnectProfileクラスから直接的に拡張してください。サンプルでは、MyToastProfileクラスとして実装しています。

プロファイルにAPIを登録するには、DConnectProfile#addApi(DConnectApi)メソッドを使用します。

### <a name="section3_4">3\.4\. API</a>
APIを実装する際は、APIのメソッドに応じて下記のいずれかのクラスを拡張してください。

* GetApi
* PutApi
* PostApi
* DeleteApi

APIのパスが /gotapi/\<profile\>/\<interface\>/\<attribute\> となる場合は、DConnectApi#getInterface()とDConnectApi#getAttribute()をオーバーライドし、それぞれ返り値として\<interface\>と\<attribute\>を返すように実装してください。

APIのパスが /gotapi/\<profile\>/\<attribute\> となる場合は、DConnectApi#getAttribute()だけをオーバーライドし、返り値として\<attribute\>を返すように実装してください。

APIのパスが /gotapi/\<profile\> となる場合は、上記のオーバーライドは不要です。
