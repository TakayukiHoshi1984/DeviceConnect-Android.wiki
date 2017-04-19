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
* [4\. SDK1.0.0からのマイグレーション](#section4)
  * [4\.1\. Device Connect APIを実装する箇所](#section4_1)
  * [4\.2\. サポートするプロファイルおよびAPIの設定](#section4_2)
  * [4\.3\. サービス管理](#section4_3)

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

本ページでは、プラグインSDK 1.1.0に移行するにあたって、プラグインのコーディングの仕方が具体的にどのように変わるかを説明します。

## <a name="section4">4\. SDK1.0.0からのマイグレーション</a>

### <a name="section4_1">4\.1\. Device Connect APIを実装する箇所</a>
特定のサービスがどのAPIをサポートしているかどうかを管理できるように、プラグインSDKからDConnectApiクラスを新たに提供します。

それに伴い、APIのコーディングは、DConnectProfileクラスのメソッドではなく、DConnectApiクラスのメソッドで行っていただくようになります。

#### 旧SDK
```
public class OldBatteryProfile extends BatteryProfile {

    @Override
    protected boolean onGetAll(final Intent request, final Intent response, final String serviceId) {
        // ここにバッテリー取得処理
        return false;
    }
}
```

#### 新SDK
```
public class NewBatteryProfile extends BatteryProfile {

   private final DConnectApi mGetAllApi = new GetApi() {
        @Override
        public boolean onRequest(final Intent request, final Intent response) {
            // ここにバッテリー取得処理
            return false;
        }
    };
    
    public ThetaBatteryProfile(final ThetaDeviceClient client) {
        addApi(mGetAllApi); // サポートするAPIを追加
    }
}
```

注：上記ではNewBatteryProfileクラスの内部クラスとしてDConnectApiクラスを実装していますが、あくまでもサンプルです。NewBatteryProfileクラスの外でDConnectApiを実装することもできます。


### <a name="section4_2">4\.2\. サポートするプロファイルおよびAPIの設定</a>
DConnectProfileは、プラグインの本体ではなく、特定のサービスに対して設定するようになります。
そうすることで、Service Informationに余計なAPIの情報が入ってしまう問題を解消します。

#### 旧SDK
```
public class MyPluginService extends DConnectMessageService {

    @Override
    public void onCreate() {
        super.onCreate();

        addProfile(new MyBatteryProfile());
        addProfile(new MyCanvasProfile());
        addProfile(new MyVibrationProfile());
    }
}
```
上記のように、いままではプラグイン本体に追加されていたプロファイル一覧をもとにService Informationを作成していました。
よって、たとえば、あるデバイスはVibrationをサポートしなくても、プラグイン全体としてサポートしていれば、そのサービスのService InformationにはVibrationが含まれてしまっていました。

#### 新SDK
今後は、DConnectServiceのインスタンスごとにプロファイルを追加します。
よって、そのサービスにとって必要なプロファイルだけを追加できます。

```
DConnectService sampleService = new DConnectService("service_id");
sampleService.addProfile(new MyBatteryProfile());
sampleService.addProfile(new MyCanvasProfile());
// Vibrationはサポートしないので、追加しない。
```

### <a name="section4_3">4\.3\. サービス管理</a>
Service DiscoveryのレスポンスはSDKで自動化するようになります。
ただし、デバイスのライフサイクルに合わせて、DConnectServiceを管理していただく必要があります。

#### 旧SDK
（旧SDKにはDConnectServiceクラスは無し）

#### 新SDK
まず、新しいデバイスが見つかったら、DConnectServiceを生成して、DConnectServiceProviderへ登録します。
DConnectServiceProviderはプラグイン本体から取得できます。

```
public void onFound(final MyDevice device) {
	DConnectService service = getServiceProvider().getService(device.getId());
    if (service == null) {
        service = new MyService(device);
        getServiceProvider().addService(service);
    }
}
```

その後、デバイスとの接続が完了したら、onlineフラグをtrueに変更します。

```
public void onConnected(final MyDevice device) {
	DConnectService service = getServiceProvider().getService(device.getId());
    if (service != null) {
        service.setOnline(true);
    }
}
```

その後、デバイスとの接続が切断されたら、onlineフラグをfalseに変更します。

```
public void onDisconnected(final MyDevice device) {
	DConnectService service = getServiceProvider().getService(device.getId());
    if (service != null) {
        service.setOnline(false);
    }
}
```