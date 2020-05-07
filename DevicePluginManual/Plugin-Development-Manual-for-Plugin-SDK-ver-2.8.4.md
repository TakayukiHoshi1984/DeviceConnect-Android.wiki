## <a name="section1">1. はじめに</a>
本ドキュメントでは、DeviceConnect Codegenを使用した<font color="#ff0000"><b>DeviceConnectプラグイン</b></font>の開発方法について説明します。

DeviceConnect Codegenは、Swaggerの定義ファイルを元にプラグインのスケルトンコードなどを出力するツールになります。<br>
詳しくは、[こちら](https://github.com/DeviceConnect/DeviceConnect-Codegen)をご参照ください。

なお、下記に関する知識のある読者を対象とし、これらの解説は省略します。

* Java
* Android フレームワーク
* Android Studio
* Swagger

### <a name="section1_1">1.1. Device Connectの構成</a>

<div>
    <img src="DevicePluginManual/DevicePluginManual200/architecture.png" border="0" width="400" alt="プラグインの内部構造" />
</div>

### <a name="section1_2">1.2. DeviceConnectプラグインSDK</a>

#### <a name="section1_2_1">1.2.1. GitHubアカウントの設定</a>
ビルドには、GitHubアカウントとトークンが必要になります。
以下の手順により、プロジェクトでGitHubアカウントとトークンの設定を行ってください。

1. GitHubの[Settings] > [Developer settings] > [Personal access tokens] から作成します。
2. scopeは`repo`、`write:packages`、`read:packages`にチェックを付けて生成してください。
3. プロジェクトのルートディレクトリに`github.properties`というファイルを作成して配置してください。
4. github.propertiesにユーザ名とトークンを入力してください。

```
gpr.usr={ GitHubユーザ名 }
gpr.key={ トークン }
```

以下のように環境変数を設定することで、github.propertiesの追加を省略することができます。

```sh
$ export GPR_USER={ GitHubユーザ名 }
$ export GPR_API_KEY={ トークン }
```

#### <a name="section1_2_2">1.2.2. SDKのインポート</a>

DeviceConnect Codegenによって生成されるプラグイン（のスケルトンコード）は、<b>DeviceConnectプラグインSDK</b>に依存します。DeviceConnectプラグインSDKのインポート設定は、下記のように build.gradle ファイル上に自動生成されます。

```
android {
  ...
  repositories {
      maven {
          name = "DeviceConnect-Android"
          url = uri("https://maven.pkg.github.com/DeviceConnect/DeviceConnect-Android")

          credentials {
              username = System.getenv("GPR_USER") ?: githubProperties['gpr.usr']
              password = System.getenv("GPR_API_KEY") ?: githubProperties['gpr.key']
          }
      }
  }
}
dependencies {
  implementation 'org.deviceconnect:dconnect-device-plugin-sdk:2.8.4'
}
```

DeviceConnectプラグインSDKのバージョンをアップデートしたい場合は、上記の `2.8.4` の部分を手動で変更し、Gradle Syncを実行してください。

### <a name="section1_3">1.3. Device Connect Managerとの連携</a>
Android上では、Device Connect Managerとプラグインは Intent オブジェクトを送受信することによって連携します。その Intent は下記のいずれかの経路で送信されます。実際にどの経路が使用されるかは、プラグインごとに、プラグインの実装の仕方によって決定されます。

<table>
<tr>
<th>経路</th>
<th>概要</th>
</tr>
<tr>
<td>Broadcast</td>
<td>Device Connect Managerとプラグインが互いに明示的なIntentを<a href="https://developer.android.com/guide/components/broadcasts.html">ブロードキャスト</a>します。
</td>
</tr>
<tr>
<td>Binder</td>
<td>
Device Connect Managerがプラグインに対して<a href="https://developer.android.com/guide/components/bound-services.html">バインド</a>し、プラグインSDKの定義するインターフェースを通じて、Intentを送受信します。<br>
<br>
Binderによる連携には、下記のメリットがあります。<br>
・Device Connect Manager側の設定画面でプラグインをOFFにしたときに、即座にプラグイン本体が破棄されるようになります。これによって、Android端末のリソースを節約できます。<br>
・プラグインが異常終了した場合、 Binderの切断によって即座にDevice Connect Managerが異常終了を検知できます。<br>
・[Android O以降] フォアグラウンドで動作するDevice Connect Managerとバインドすることで、OSから強制終了させられることを回避します。
</td>
</tr>
</table>

注: プラグインSDK ver 2.3.0 から、Binderによって通信することが可能になりました。

以下、連携タイプの設定方法を説明します。連携タイプの設定は、プラグインのAndroidManifest.xmlで行います。

#### <a name="section1_3_1">1.3.1. Broadcastで連携する場合の設定</a>
DeviceConnect Codegen (バージョン 1.4.0 以上) の `connection-type` オプションに `broadcast` を指定してください。
それによって、プラグインのAndroidManifest.xmlに下記のようなコンポーネントが生成されます。

```xml
<service
    android:name="com.mycompany.myplugin.MyMessageService"
    android:exported="false" />

<receiver android:name="com.mycompany.myplugin.MyMessageServiceProvider">
    <meta-data
        android:name="org.deviceconnect.android.deviceplugin"
        android:resource="@xml/com_mycompany_myplugin"/>

    <intent-filter>
        <action android:name="org.deviceconnect.action.GET"/>
        <action android:name="org.deviceconnect.action.PUT"/>
        <action android:name="org.deviceconnect.action.POST"/>
        <action android:name="org.deviceconnect.action.DELETE"/>

        <!-- uninstall notification -->
        <action android:name="android.intent.action.PACKAGE_FULLY_REMOVED"/>
        <data android:scheme="package"/>
    </intent-filter>
</receiver>
```

ここでは MyMessageServiceというクラスでプラグインの本体が実装されているものとしています。Device Connect ManagerからBinderで接続されることを回避するために、MyMessageServiceクラスの `export` 属性は `false` にする必要があります。

MyMessageServiceProviderというクラスでBroadcast Intentを受信することを前提にしています。このクラスにプラグイン設定ファイル(のリソースID)を示す `meta-data` 要素を追加することで、「MyMessageServiceProviderクラスがDeviceConnectリクエストの送信先である」とDevice Connect Managerによって認識されるようになります。

#### <a name="section1_3_2">1.3.2. Binderで連携する場合の設定</a>
Binderで連携する場合は、連携対象とするDevice Connect Managerのバージョンの範囲によって２通りの設定があります。

#### <a name="section1_3_2_1">1.3.2.1. Binder対応前のDevice Connect Managerとも通信したい場合</a>
DeviceConnect Codegen (バージョン 1.4.0 以上) の `connection-type` オプションに `binder` を指定するか、または `connection-type` オプションを省略してください。
それによって、プラグインのAndroidManifest.xmlに下記のようなコンポーネントが生成されます。

```xml
<service
    android:name="com.mycompany.myplugin.MyMessageService"
    android:exported="true">
    <meta-data
        android:name="org.deviceconnect.android.deviceplugin"
        android:resource="@xml/com_mycompany_myplugin"/>
</service>

<receiver android:name="com.mycompany.myplugin.MyMessageServiceProvider">
    <meta-data
        android:name="org.deviceconnect.android.deviceplugin"
        android:resource="@xml/com_mycompany_myplugin"/>

    <intent-filter>
        <action android:name="org.deviceconnect.action.GET"/>
        <action android:name="org.deviceconnect.action.PUT"/>
        <action android:name="org.deviceconnect.action.POST"/>
        <action android:name="org.deviceconnect.action.DELETE"/>

        <!-- uninstall notification -->
        <action android:name="android.intent.action.PACKAGE_FULLY_REMOVED"/>
        <data android:scheme="package"/>
    </intent-filter>
</receiver>
```

Broadcastでの連携と同様、MyMessageServiceというクラスでプラグインの本体が実装されているものとしています。Device Connect Managerからプラグイン本体をバインドできるようにするために、MyMessageServiceクラスの `exported` 属性を `true` にする必要があります。

Binder対応前のDevice Connect Managerとの互換性を考慮し、MyMessageServiceProviderによって、Broadcast経由でのDeviceConnectリクエストを受信できるように設定しています。

#### <a name="section1_3_2_2">1.3.2.2. Binder対応後のDevice Connect Managerとのみ通信すれば良い場合</a>
この場合も、まずは 1.3.2.1 節の場合と同じオプション指定でプラグインを生成してください。

```xml
<service
    android:name="com.mycompany.myplugin.MyMessageService"
    android:exported="true">
    <meta-data
        android:name="org.deviceconnect.android.deviceplugin"
        android:resource="@xml/com_mycompany_myplugin"/>
</service>

<receiver android:name="com.mycompany.myplugin.MyMessageServiceProvider">
    <intent-filter>
        <!-- uninstall notification -->
        <action android:name="android.intent.action.PACKAGE_FULLY_REMOVED"/>
        <data android:scheme="package"/>
    </intent-filter>
</receiver>
```

プラグイン生成後、上記のように、MyMessageServiceProviderが Device Connect Managerのアンインストール通知だけを受信するような設定に手動で変更してください。

## <a name="section2">2. 準備</a>
ここでは、プラグインを開発するために必要な準備を説明します。

### <a name="section2_1">2.1. 開発環境</a>

* Android Studio 3.6.0 以上
* DeviceConnect Codegen 1.9.1 以上

Android Studioは、<a href="https://developer.android.com/studio/index.html?hl=ja">ここ</a>からインストールをしてください。<br>
DeviceConnect Codegenは、[ここ](https://github.com/DeviceConnect/DeviceConnect-Codegen/releases)からインストールをしてください。

DeviceConnect Codegenをインストールする以下のようディレクトリが生成されます。
<div>
    <a href="DevicePluginManual/DevicePluginManual200/DeviceConnectCodegen_project.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectCodegen_project.png" border="0" width="180" alt="DeviceConnect Codegen" />
    </a>
</div>

## <a name="section3">3. スケルトーンコードの出力</a>
DeviceConnect Codegenを使用して、プラグインのスケルトンコードを出力します。<br>
ここでは、DeviceConnect Codegenの簡単な使い方を説明します。

### <a name="section3_1">3.1. サポートするAPIの決定</a>
sample-profile-specsフォルダに、プラグインで使用したいAPIを定義したJSONファイルを配置します。配置するJSONファイルは、[Swagger2.0](http://swagger.io/specification/)でAPIを定義したファイルになります。<br>

標準で仕様を策定しているJSONファイルは、standard-profile-specsフォルダに格納してありますので、こちらからコピーして使用してください。

JSONファイルを配置するディレクトリはsample-profile-specsフォルダから変更することもできます。<br>
この後にDeviceConnect Codegenで詳しく説明します。

### <a name="section3_2">3.2. DeviceConnect Codegenの設定</a>
android-plugin.sh に DeviceConnect Codegen の設定を行います。<br>

```
# スケルトンコード種別: Androidプラグイン
LANG="deviceConnectAndroidPlugin"
```
出力するスケルトンコードの種類を設定します。<br>
ここでは、Androidプラグインを出力しますので、deviceConnectAndroidPluginを指定します。<br>

```
# プロファイル定義ファイルのディレクトリ
SPEC="./sample-profile-specs/swagger.json"
```
プラグインがサポートするAPIの定義ファイルを指定します。<br>
JSON形式もしくはYAML形式のファイルを指定することができます。

```
# スケルトンコード出力先
OUTPUT_DIR="./output/Android/MyPlugin"
```
スケルトンコードを出力する先のディレクトリを指定します。<br>
指定されたディレクトリが存在しない場合には、作成します。<br>
指定されたディレクトリが存在する場合には、上書きします。

```
# Androidプラグインのパッケージ名
PACKAGE_NAME="com.mydomain.myplugin"
```
Androidプラグインのパッケージ名を指定します。<br>
Androidアプリケーションのパッケージ名になりますので、特殊文字などのパッケージ名に使用できない文字は指定できません。

```
# Androidプラグインの表示名
DISPLAY_NAME="MyPlugin"
```
Androidプラグインのアプリケーション名を指定します。<br>

```
# Androidプラグインの連携タイプ
CONNECTION_TYPE="binder"
```
Androidプラグインの連携タイプを指定します。<br>
Binderの場合は `binder` または省略、Broadcastの場合は `broadcast` と指定してください。

### <a name="section3_3">3.3. DeviceConnect Codegenの実行</a>

```
$ cd samples
$ ./android-plugin.sh
```
シェルを実行することで、OUTPUT_DIR で指定したディレクトリにスケルトンコードを出力します。

出力されたスケルトンコードは以下のようになります。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/DeviceConnectCodegen_output.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectCodegen_output.png" border="0" width="180" alt="プロジェクト出力先" />
    </a>
</div>

### <a name="section3_4">3.4. スケルトーンコードの実行</a>
出力されたスケルトンコードを Android Studio にインポートします。

Android Studioを起動し、Open an existing Android Studio projectを選択します。
<div>
    <a href="DevicePluginManual/DevicePluginManual200/AndroidStudio_01.png">
        <img src="DevicePluginManual/DevicePluginManual200/AndroidStudio_01.png" border="0" width="320" alt="Android Studio" />
    </a>
</div>

Open File or Projectのダイアログ上で、DeviceConnect Codegenから出力したディレクトリを指定します。
<div>
    <a href="DevicePluginManual/DevicePluginManual200/AndroidStudio_02.png">
        <img src="DevicePluginManual/DevicePluginManual200/AndroidStudio_02.png" border="0" width="240" alt="Android Studio" />
    </a>
</div>

プラグインのプロジェクトをインポートするとプロジェクトにエラーが発生して、実行することができません。<br>
Android Studioのメニューからpluginを選択してEdit Configurationを選択して、プロジェクトの設定ダイアログを表示します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/AndroidStudio_03.png">
        <img src="DevicePluginManual/DevicePluginManual200/AndroidStudio_03.png" border="0" width="480" alt="Android Studio" />
    </a>
</div>

Launch Optionsの設定をDefault ActivityからNothingに変更して、OKを押下します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/AndroidStudio_04.png">
        <img src="DevicePluginManual/DevicePluginManual200/AndroidStudio_04.png" border="0" width="320" alt="Android Studio" />
    </a>
</div>

pluginからバツのマークが消えますので、Android Studioから実行ボタンを押下します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/AndroidStudio_05.png">
        <img src="DevicePluginManual/DevicePluginManual200/AndroidStudio_05.png" border="0" width="180" alt="Android Studio" />
    </a>
</div>

これで、Android端末にプラグインがインストールされます。

### <a name="section3_5">3.5. スケルトーンコードの確認</a>
Managerを起動し、サービスの一覧にMyPlugin Serviceが表示されていれば、インストールに成功しています。

MyPlugin Servcieを押下して、各サービスの確認画面へ遷移します。
<div>
    <a href="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_01.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_01.png" border="0" width="180" alt="Android Studio" />
    </a>
</div>


batteryを押下して、各プロファイルの確認画面へ遷移します。
<div>
    <a href="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_02.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_02.png" border="0" width="180" alt="Android Studio" />
    </a>
</div>


GET /gotapi/batteryを押下して、APIの実行メニューを開きます。<br>
Send Requestボタンを押下して、APIを実行します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_03.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_03.png" border="0" width="180" alt="Android Studio" />
    </a>
</div>

レスポンスに値が返ってくることが確認できます。

## <a name="section4">4. DConnectServiceの実装</a>
ここでは、プラグインが管理するサービスの実装方法を説明します。

### 4.1. DConnectServiceの登録
まず、プラグインが管理するサービスは、DConnectServiceを作成します。<br>

次に、実装したDConnectServiceをDConnectMessageService#getServiceProvider()で取得できるDConnectServiceProviderに追加することで管理します。

Service Discoveryでサービスが検索された時に、Device Connect Plugin SDKはDConnectServiceProviderに登録されているDConnectServiceの一覧を返却します。<br>

MyMessageService.javaで以下のようにしてサービスを追加しています。

```java
DConnectService service = new DConnectService("my_service_id");
// TODO サービス名の設定
service.setName("MyPlugin Service");
// TODO サービスの使用可能フラグのハンドリング
service.setOnline(true);
// TODO ネットワークタイプの指定 (例: BLE, Wi-Fi)
service.setNetworkType(NetworkType.UNKNOWN);
service.addProfile(new MyBatteryProfile());
service.addProfile(new MyCanvasProfile());
service.addProfile(new MyDeviceOrientationProfile());
getServiceProvider().addService(service);
```

複数のサービスを管理する場合には、必要なサービス分だけ追加します。

DConnectServiceは、コンストラクタに渡すサービスIDで管理していますので、ユニークな値を指定します。<br>
また、サービスIDが重複した場合には上書きします。<br>

### 4.2. DConnectProfileの追加
DConnectService#addProfile()で追加したプロファイルが、そのサービスで使用できるプロファイルになります。<br>
サービスで必要なプロファイルを実装して、追加します。

また、プラグインを作っている最中にプロファイルを追加する場合は、以下の場所にプロファイル名を追加する必要があります。<br>
<br>
res/xml/deviceplugin.xml

```
<?xml version="1.0" encoding="UTF-8"?>
<deviceplugin-provider>
    <profile name="battery" />
    <profile name="canvas" />
    <profile name="deviceOrientation" />
    <profile name="serviceDiscovery" />
    <profile name="serviceInformation" />
    <profile name="system" />

</deviceplugin-provider>
```

LocalOAuth時に、こちらのファイルは利用されます。

### 4.3. DConnectServiceの接続状態
周辺機器は常に接続されている訳ではなく、接続が切れている場合があります。<br>
それらを識別するためにDConnectService#setOnline()で接続状態を管理します。<br>
`true`の場合には接続状態、`false`の場合には切断状態を表します。

サービスの接続状態に合わせて、DConnectService#setOnline()の値を設定します。

## <a name="section5">5. プロファイルの実装</a>
ここでは、DeviceConnect Codegenで出力したプロファイルの実装方法を説明します。

標準化を行なっている各プロファイルの定義は、[こちら](https://github.com/DeviceConnect/DeviceConnect-Spec)で行なっています。

また、各プロファイルの定義は、HTTPリクエストの形式で行われています。<br>
プラグインにリクエストが配送されてくる時には、Intentになっていますので、その変換方法については、[こちらのManagerとプラグインの通信について](Manager-Plugin-Communication-Format)を参照してください。

### <a name="">5.1. 同期でレスポンスを返却</a>
確認したバッテリーの情報を取得するAPIは、`MyBatteryProfile.java`で登録されている以下の関数で実装しています。

```java
    // GET /gotapi/battery/
    addApi(new GetApi() {
        @Override
        public boolean onRequest(final Intent request, final Intent response) {
            String serviceId = (String) request.getExtras().get("serviceId");

            // TODO ここでAPIを実装してください. 以下はサンプルのレスポンス作成処理です.
            setResult(response, DConnectMessage.RESULT_OK);
            Bundle root = response.getExtras();
            root.putBoolean("charging", false);
            root.putLong("dischargingTime", 0L);
            root.putFloat("level", 0.0f);
            root.putLong("chargingTime", 0L);
            response.putExtras(root);
            return true;
        }
    });
```

responseに設定している値を変更することで、アプリケーションに返されるレスポンスの値が変更されます。<br>
実際にlevelの値を以下のように変更してみて確認してください。<br>

```
root.putFloat("level", 0.5f);
```

3.4. スケルトーンコードの実行で、行った手順を再度を行いバッテリーの値が変更されていれば、修正成功です。

### <a name="section5_2">5.2. 非同期でレスポンスを返却</a>
レスポンスは、非同期に返却することもできます。

関数の返り値を`false`にして、非同期に `DConnectMessageService#sendResponse(Intent)` もしくは`DConnectProfile#sendResponse(Intent)`を使用してレスポンスを返却します。

以下のサンプルでは、1秒後にレスポンスを返却します。

```java
    // GET /gotapi/battery/
    addApi(new GetApi() {
        @Override
        public boolean onRequest(final Intent request, final Intent response) {
            String serviceId = (String) request.getExtras().get("serviceId");

            Executors.newSingleThreadExecutor().submit(new Runnable() {
                @Override
                public void run() {

                    // 1秒待つ
                    try {
                        Thread.sleep(1000);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }

                    setResult(response, DConnectMessage.RESULT_OK);
                    Bundle root = response.getExtras();
                    root.putBoolean("charging", false);
                    root.putLong("dischargingTime", 0L);
                    root.putFloat("level", 0.0f);
                    root.putLong("chargingTime", 0L);
                    response.putExtras(root);

                    // レスポンスを返却
                    sendResponse(response);
                }
            });

            // 非同期でレスポンスを返却する場合はfalseにする
            return false;
        }
    });
```

処理に時間がかかり即座にレスポンスを返却できない場合には、上記のように非同期で処理を行い、最後にレスポンスを返却することができます。

ただし、Managerは、プラグインから30秒以内返答がない場合に、アプリケーションにタイムアウトエラーを返却します。

プラグインは、出来るだけ速くレスポンスを返却するようにしてください。

### <a name="section5_3">5.3. エラーレスポンスを返却</a>
エラーレスポンスを返却したい場合には、`MessageUtils`を使用します。<br>
MessageUtilsには、Device Connect で定義されているエラーを簡単に設定できるメソッドが用意されています。

以下のサンプルではパラメータ異常の場合のエラーを設定します。

```java
    // GET /gotapi/battery/
    addApi(new GetApi() {
        @Override
        public boolean onRequest(final Intent request, final Intent response) {
            String serviceId = (String) request.getExtras().get("serviceId");

            // パラメータ異常エラーを設定
            MessageUtils.setInvalidRequestParameterError(response, "Invalid a parameter.");

            return true;
        }
    });
```

プラグインは、エラーに合わせてエラーコードとエラーメッセージを指定して返却するようにしてください。

## <a name="section6">6. 独自プロファイルの実装</a>
ここでは、送信したメッセージを返却するだけの簡単なプロファイルを作成します。

### <a name="section6_1">6.1. 独自プロファイルを定義</a>
以下のsample-profile-specs/swagger.jsonに以下の定義を追加して、DeviceConnect Codegenを実行します。

```javascript
{
    "swagger": "2.0",
    "info": {
        "title": "Device Connect API",
        "version": "2.0.0",
        "description": ""
    },
    "consumes": [],
    "basePath": "/gotapi",
    "paths": {
        "/echo": {
            "get": {
                "x-type": "one-shot",
                "summary": "Echo",
                "description": "送られてきたメッセージを、そのまま返却するAPI",
                "parameters": [
                    {
                        "name": "serviceId",
                        "in": "query",
                        "required": true,
                        "type": "string"
                    },
                    {
                        "name": "message",
                        "in": "query",
                        "required": true,
                        "type": "string"
                    }
                ],
                "responses": {
                    "200": {
                        "description": "Echo",
                        "schema": {
                            "$ref": "#/definitions/EchoResponse"
                        }
                    }
                }
            }
        },

        // ...省略 ...

    },
    "definitions": {
        "EchoResponse": {
            "type": "object",
            "allOf": [
                {
                    "$ref": "#/definitions/CommonResponse"
                },
                {
                    "type": "object",
                    "required": [
                        "message"
                    ],
                    "properties": {
                        "message": {
                            "type": "string",
                            "description": "メッセージ"
                        }
                    }
                }
            ]
        },

        // ...省略 ...

    }
}
```

DeviceConnect Codegenで生成されたプロジェクトに新たにMyEchoProfile.javaが追加されています。

echo.jsonは、Swagger2.0の仕様に沿って作成しています。<br>
Swagger2.0の仕様を確認したい場合は、[こちら](http://swagger.io/specification/)をご参照してください。

### <a name="section6_2">6.2. 独自プロファイルを実装</a>

##### MyEchoProfile.java

```java
package com.mydomain.myplugin.profiles;

import android.content.Intent;
import android.os.Bundle;

import org.deviceconnect.android.profile.DConnectProfile;
import org.deviceconnect.android.profile.api.GetApi;
import org.deviceconnect.message.DConnectMessage;

public class MyEchoProfile extends DConnectProfile {

    public MyEchoProfile() {

        // GET /gotapi/echo/
        addApi(new GetApi() {
            @Override
            public boolean onRequest(final Intent request, final Intent response) {
                String serviceId = (String) request.getExtras().get("serviceId");
                String message = (String) request.getExtras().get("message");

                // TODO ここでAPIを実装してください. 以下はサンプルのレスポンス作成処理です.
                setResult(response, DConnectMessage.RESULT_OK);
                Bundle root = response.getExtras();
                root.putString("message", "test");
                response.putExtras(root);
                return true;
            }
        });

    }

    @Override
    public String getProfileName() {
        return "echo";
    }
}
```

出力された MyEchoProfile.java を開き、以下の箇所を修正します。

```java
root.putString("message", "test");
```

を以下のように修正します。

```java
root.putString("message", message);
```

上記の修正を行ったらプラグインをビルドし、インストールを行います。<br>

### <a name="section6_3">6.3. 独自プロファイルの確認</a>
Managerを起動して、MyPlugin Serviceを開きます。<br>
echoプロファイルが追加されていますので、echoのアイコンを押下して、プロファイル確認画面を開きます。<br>

<div>
    <a href="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_04.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_04.png" border="0" width="180" alt="Android Studio" />
    </a>    
    <a href="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_05.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_05.png" border="0" width="180" alt="Android Studio" />
    </a>
</div>

messageに入力した文字列がレスポンスのJSONに返却されていることが確認できます。

## <a name="section7">7. 設定画面の実装</a>
プラグインの設定画面は、`MySystemProfile.java`で実装している`getSettingPageActivity()`で返却しているActivityを表示します。<br>

スケルトンコードでは、`MySettingActivity.java`を設定画面として表示します。<br>
このActivity上で、周辺機器との接続や切断の管理を実装します。

設定画面が不要な場合には、`getSettingPageActivity()`で`null`を返却します。

##### MySystemProfile.java

```java
package com.mydomain.myplugin.profiles;

import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;

import com.mydomain.myplugin.MySettingActivity;
import org.deviceconnect.android.profile.SystemProfile;


public class MySystemProfile extends SystemProfile {
    @Override
    protected Class<? extends Activity> getSettingPageActivity(final Intent request, final Bundle param) {
        // TODO 設定画面が不要な場合、null を返却してください.
        return MySettingActivity.class;
    }
}
```

### 設定画面からMyMessageServiceを呼び出す
設定画面から`MyMessageService`を呼び出して、情報を共有する場合には、以下のようにして`MyMessageService`をバインドします。

##### MySettingActivity.java

```java
package com.mydomain.myplugin;

import android.app.Activity;
import android.content.ComponentName;
import android.content.Context;
import android.content.Intent;
import android.content.ServiceConnection;
import android.os.Bundle;
import android.os.IBinder;

import org.deviceconnect.android.message.DConnectMessageService;

public class MySettingActivity extends Activity {

    private MyMessageService mMyMessageService;
    private boolean mBound;

    @Override
    protected void onCreate(final Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_setting);

        // TODO デバイスとの接続等で手動操作が必要な場合は、設定画面を実装してください.
        // TODO 不要な場合は削除してください.
    }

    @Override
    protected void onResume() {
        super.onResume();
        bindMessageService();
    }

    @Override
    protected void onPause() {
        unbindMessageService();
        super.onPause();
    }

    private void bindMessageService() {
        if (!mBound) {
            Intent intent = new Intent(getApplicationContext(), MyMessageService.class);
            bindService(intent, mConnection, Context.BIND_AUTO_CREATE);
        }
    }

    private void unbindMessageService() {
        if (mBound) {
            unbindService(mConnection);
            mBound = false;
        }
    }

    private ServiceConnection mConnection = new ServiceConnection() {
        @Override
        public void onServiceConnected(final ComponentName name, final IBinder service) {
            mMyMessageService = (MyMessageService) ((DConnectMessageService.LocalBinder) service).getMessageService();
            mBound = true;
        }

        @Override
        public void onServiceDisconnected(final ComponentName name) {
            mBound = false;
        }
    };
}
```

設定画面において、接続しているサービスの管理を行う場合には、MyMessageServiceにバインドします。<br>
あとは、管理に必要なメソッドをMyMessageServiceに実装してMySettingActivityから呼び出して使用します。

## <a name="section8">8. イベントの実装</a>
イベントの管理を行う上で`EventManager`というユーティリティクラスを用意していますので、ここでは、`EventManager`の使用方法を説明します。<br>

イベントを発生させるためには、以下のようなシーケスになるように実装する必要があります。
<div>
    <a href="DevicePluginManual/DevicePluginManual200/sequence_event.png">
        <img src="DevicePluginManual/DevicePluginManual200/sequence_event.png" border="0" width="480" alt="Android Studio" />
    </a>    
</div>

### <a name="">8.1. イベントの登録</a>
イベントを登録する場合には、以下の関数を使用します。

> EventManager#addEvent(request)
>
* 'request' : PutApi#onRequest()の引数に渡されてくるリクエストを渡します。

##### サンプル

```java
    // PUT /gotapi/battery/onChargingChange
    addApi(new PutApi() {
        @Override
        public String getAttribute() {
            return "onChargingChange";
        }

        @Override
        public boolean onRequest(final Intent request, final Intent response) {
            String serviceId = (String) request.getExtras().get("serviceId");
            Long interval = parseLong(request, "interval");

            if (interval == null) {
                interval = 1000L;
            }
            EventError error = EventManager.INSTANCE.addEvent(request);
            switch (error) {
                case NONE:
                    setResult(response, DConnectMessage.RESULT_OK);

                    // 以下、サンプルのイベントの定期的送信を開始.
                    String taskId = serviceId;
                    TimerTask task = new TimerTask() {
                        @Override
                        public void run() {
                            Event event = EventManager.INSTANCE.getEvent(request);
                            Intent message = EventManager.createEventMessage(event);
                            Bundle root = message.getExtras();
                            Bundle battery = new Bundle();
                            battery.putBoolean("charging", false);
                            root.putBundle("battery", battery);
                            message.putExtras(root);
                            sendEvent(message, event.getAccessToken());
                        }
                    };
                    startTimer(taskId, task, interval);
                    break;
                case INVALID_PARAMETER:
                    MessageUtils.setInvalidRequestParameterError(response);
                    break;
                default:
                    MessageUtils.setUnknownError(response);
                    break;
            }
            return true;
        }
    });
```

このサンプルでは、1秒ごとにバッテリーのchargingイベントを送信します。<br>

### 8.2. イベントの解除
イベントを解除する場合には、以下の関数を使用します。

> EventManager#removeEvent(request)
>
* 'request' : PutApi#onRequest()の引数に渡されてくるリクエストを渡します。

##### サンプル

```java
    // DELETE /gotapi/battery/onChargingChange
    addApi(new DeleteApi() {
        @Override
        public String getAttribute() {
            return "onChargingChange";
        }

        @Override
        public boolean onRequest(final Intent request, final Intent response) {
            String serviceId = (String) request.getExtras().get("serviceId");

            EventError error = EventManager.INSTANCE.removeEvent(request);
            switch (error) {
                case NONE:
                    setResult(response, DConnectMessage.RESULT_OK);

                    // 以下、サンプルのイベントの定期的送信を停止.
                    String taskId = serviceId;
                    stopTimer(taskId);
                    break;
                case INVALID_PARAMETER:
                    MessageUtils.setInvalidRequestParameterError(response);
                    break;
                case NOT_FOUND:
                    MessageUtils.setUnknownError(response, "Event is not registered.");
                    break;
                default:
                    MessageUtils.setUnknownError(response);
                    break;
            }
            return true;
        }
    });
```

イベントの解除については、アプリケーション開発者が停止要求を行うのを忘れたり、アプリケーションが強制終了するなどされて停止要求が来ない可能性があります。

その為に、アプリケーションからの停止要求以外にもイベントを解除するタイミングを用意しています。

* `MyMessageService#onManagerTerminated` : Managerがアンインストールされたことを通知します。
* `MyMessageService#onManagerEventTransmitDisconnected` : WebSocketの接続が切断されたことを通知します。
* `MyMessageService#onDevicePluginReset` : プラグインのリセット要求を通知します。

これらのタイミングにおいて、イベントの解除を行うことで不要になったセンサーを停止します。

### 8.3. イベントの送信
登録されているイベントは、以下の関数で取得することができます。

> EventManager#getEventList(serviceId, profile, inter, attribute)
>
* 'serviceId' : イベントを発生させるサービスのID。
* 'profile' : 発生させるイベントのプロファイル名。
* 'inter' : 発生させるイベントのインターフェース。(省略する場合にはnull)
* 'attribute' : 発生させるイベントのアトリビュート。(省略する場合にはnull)

送信するイベントを取得し、`EventManager#createEventMessage(Event)`でEventからIntentを作成します。<br>

作成したイベント用Intentは、`DConnectProfile#sendEvent(Intent, String)`を使用して、送信します。<br>

##### サンプル

```java
List<Event> events = EventManager.INSTANCE.getEvent(serviceId, "battery", null, "onChargingChange");
for (Event event : events) {
    Intent message = EventManager.createEventMessage(event);
    Bundle root = message.getExtras();
    Bundle battery = new Bundle();
    battery.putBoolean("charging", false);
    root.putBundle("battery", battery);
    message.putExtras(root);
    sendEvent(message, event.getAccessToken());
}
```

## <a name="section9">9. リソースの提供</a>
ここでは、リソースをプラグインからアプリケーションに提供する方法を説明します。

### 9.1. 準備
リソースをアプリケーションに返却する為に、MediaStreamRecordingを実装します。<br>

standard-profile-specs/deviceOrientation.jsonをsample-profile-specsにコピーして、DeviceConnect Codegenでプロジェクトを出力します。

出力されたプロジェクトのplugin/src/main/res/drawable-xxhdpi/ic_launcher.pngをplugin/src/main/assetsにコピーします。<br>
この画像をアプリケーションに渡すサンプルを作成します。

### 9.2. ContentProviderを利用
ContentProviderを利用して、リソースをプラグインからアプリケーションに返却する方法を説明します。

ContentProviderを利用するにあたり、Device Connect SDKでは、`FileManager`というユーティリティクラスを用意しています。<br>
この以下のサンプルでは、このFileManagerを使用してアプリケーションにリソースを渡します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/sequence_resource_content_provider.png">
        <img src="DevicePluginManual/DevicePluginManual200/sequence_resource_content_provider.png" border="0" width="460" alt="Android Studio" />
    </a>
</div>

##### AndroidManifest.xmlの修正
ContentProviderを利用しますので、以下のようにAndroidManifext.xmlに`provider`タグを追記します。<br>
`android:authorities`は、ユニークになるようにパッケージ名などを利用します。
また、ファイル保存先のフォルダ指定を行うfilelocation.xmlを`meta-data`タグで指定します。

```xml
<!-- ContentProvider設定 -->
<provider
    android:name="org.deviceconnect.android.provider.FileProvider"
    android:authorities="org.deviceconnect.android.deviceplugin.myservice.provider"
    android:exported="true" >
    <meta-data
        android:name="filelocation"
        android:resource="@xml/filelocation" />
</provider>
```

保存先のフォルダ設定するファイルは、res/xml/filelocation.xmlに以下の設定を保存します。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<file-locations xmlns:android="http://schemas.android.com/apk/res/android" >
    <internal-location path="myservice" />
</file-locations>
```

`internal-location`タグでは、アプリケーションフォルダ内にmyserviceというフォルダを作成して、ファイルを保存します。<br>
SDカードなどの外部フォルダに保存したい場合には、`external-location`を指定します。<br>
SDカードに保存する場合には、パーミッションが追加で必要になります。

```
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
```

ただし、SDカードにデータを保存する場合には、他のアプリからも参照されますので注意が必要になります。

##### MyMediaStreamRecordingProfile.javaの実装
`MyMediaStreamRecordingProfile`に以下のように実装を追加します。<br>
ここでは、わかりやすく写真撮影APIのみを実装し、他のAPIは削除します。

```java
package com.mydomain.myplugin.profiles;

import android.content.Intent;
import android.content.res.AssetManager;
import android.os.Bundle;
import android.support.annotation.NonNull;

import org.deviceconnect.android.message.MessageUtils;
import org.deviceconnect.android.profile.DConnectProfile;
import org.deviceconnect.android.profile.api.PostApi;
import org.deviceconnect.android.provider.FileManager;
import org.deviceconnect.message.DConnectMessage;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;

public class MyMediaStreamRecordingProfile extends DConnectProfile {

    private FileManager mFileMgr;
    private String mUri;

    public MyMediaStreamRecordingProfile() {

        // POST /gotapi/mediaStreamRecording/takePhoto
        addApi(new PostApi() {
            @Override
            public String getAttribute() {
                return "takePhoto";
            }

            @Override
            public boolean onRequest(final Intent request, final Intent response) {
                String serviceId = (String) request.getExtras().get("serviceId");
                String target = (String) request.getExtras().get("target");

                if (mFileMgr == null) {
                    mFileMgr = new FileManager(getContext());
                    ByteArrayInputStream bais = new ByteArrayInputStream(getResourceData());
                    mFileMgr.saveFile("icon.png", bais, new FileManager.SaveFileCallback() {
                        @Override
                        public void onSuccess(@NonNull String s) {
                            mUri = s;
                            setResult(response, DConnectMessage.RESULT_OK);
                            Bundle root = response.getExtras();
                            root.putString("uri", mUri);
                            root.putString("path", "test");
                            response.putExtras(root);
                            sendResponse(response);
                        }

                        @Override
                        public void onFail(@NonNull Throwable throwable) {
                            MessageUtils.setUnknownError(response, "Cannot save a file.");
                            sendResponse(response);
                        }
                    });

                    // 非同期でレスポンスを返却するのでfalse
                    return false;
                } else {
                    setResult(response, DConnectMessage.RESULT_OK);
                    Bundle root = response.getExtras();
                    root.putString("uri", mUri);
                    root.putString("path", "test");
                    response.putExtras(root);
                    return true;
                }
            }
        });
    }

    @Override
    public String getProfileName() {
        return "mediaStreamRecording";
    }

    public byte[] getResourceData() {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        try {
            AssetManager mgr = getContext().getAssets();
            InputStream in = mgr.open("ic_launcher.png");
            int len;
            byte[] buf= new byte[4096];
            while ((len = in.read(buf)) > 0) {
                out.write(buf, 0, len);
            }
            in.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
        return out.toByteArray();
    }
}
```

FileManager#saveFile()が非同期になっていますが、これは、Android OS 6.0以降では、SDカードへのファイルアクセスにユーザ許可が必要になった為です。<br>

##### MediaStreamRecordingの実行
MyServiceからMediaStreamRecordingを選択し、POST /gotapi/mediaStreamRecording/takePhoto を実行します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/architecture_streaming.png">
        <img src="DevicePluginManual/DevicePluginManual200/DeviceConnectManager_06.png" border="0" width="240" alt="Android Studio" />
    </a>
</div>

レスポンスに、URIが返ってきますので、クリックすることで、保存した画像を表示することができます。

### 9.3. Webサーバを利用
Webサーバを利用して、リソースをプラグインからアプリケーションに返却する方法を説明します。<br>

レスポンスにURIを返却して、アプリから直接プラグインが立ち上げたWebサーバにアクセスして、自由なデータのやり取りを行います。<br>

<div>
    <a href="DevicePluginManual/DevicePluginManual200/sequence_resource_streaming.png">
        <img src="DevicePluginManual/DevicePluginManual200/sequence_resource_streaming.png" border="0" width="460" alt="Android Studio" />
    </a>
</div>

##### AndroidManifest.xmlの修正
プラグインでWebサーバを立ち上げる為には、AndroidManifest.xmlに以下のパーミッションを追加します。<br>
このパーミッションがないとHTTP通信が行えません。

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

##### MyServer.java

```java
package com.mydomain.myplugin;

import java.io.BufferedReader;
import java.io.BufferedWriter;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.OutputStream;
import java.io.OutputStreamWriter;
import java.net.ServerSocket;
import java.net.Socket;
import java.util.concurrent.Executors;

public class MyServer {
    private static final String CRLF = "\r\n";

    private ServerSocket mServerSocket;
    private boolean mStopFlag;

    private byte[] mImageData;

    public void setImageData(byte[] imageData) {
        mImageData = imageData;
    }

    public synchronized void start() throws IOException {
        if (mServerSocket != null) {
            throw new IllegalStateException("MyServer is already running.");
        }

        mServerSocket = new ServerSocket(9000);
        mStopFlag = false;

        Executors.newSingleThreadExecutor().submit(new Runnable() {
            @Override
            public void run() {
                try {
                    startServerSocket();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        });
    }

    public synchronized void stop() throws IOException {
        if (mServerSocket == null) {
            throw new IllegalStateException("MyServer is not running.");
        }
        mStopFlag = true;
        mServerSocket.close();
        mServerSocket = null;
    }

    public synchronized boolean isRunning() {
        return !mStopFlag && mServerSocket != null;
    }

    private void startServerSocket() throws IOException {
        while (!mStopFlag) {
            startSocket(mServerSocket.accept());
        }
    }

    private void startSocket(final Socket socket) {
        Executors.newSingleThreadExecutor().submit(new Runnable() {
            @Override
            public void run() {
                try {
                    BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream(), "UTF-8"));
                    String line = in.readLine();
                    while (line != null && !line.isEmpty()) {
                        line = in.readLine();
                    }

                    OutputStream out = socket.getOutputStream();
                    BufferedWriter bw = new BufferedWriter(new OutputStreamWriter(out));
                    bw.write("HTTP/1.1 200 OK" + CRLF);
                    bw.write("Server: MyServer" + CRLF);
                    bw.write("Connection: close" + CRLF);
                    bw.write("Content-Type: image/png" + CRLF);
                    bw.write(CRLF);
                    bw.flush();
                    out.write(mImageData);
                    out.flush();
                } catch (IOException e) {
                } finally {
                    try {
                        socket.close();
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }
            }
        });
    }
}
```

上記のようにWebサーバを用意します。<br>
このWebサーバは、assetsの中にある画像データを返却するだけの簡単な作りになっています。

##### MyMediaStreamRecordingProfile.java

```java
package com.mydomain.myplugin.profiles;

import android.content.Intent;
import android.content.res.AssetManager;
import android.os.Bundle;

import com.mydomain.myplugin.MyServer;

import org.deviceconnect.android.message.MessageUtils;
import org.deviceconnect.android.profile.DConnectProfile;
import org.deviceconnect.android.profile.api.PostApi;
import org.deviceconnect.message.DConnectMessage;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;

public class MyMediaStreamRecordingProfile extends DConnectProfile {

    private MyServer mMyServer;

    public MyMediaStreamRecordingProfile() {

        // POST /gotapi/mediaStreamRecording/takePhoto
        addApi(new PostApi() {
            @Override
            public String getAttribute() {
                return "takePhoto";
            }

            @Override
            public boolean onRequest(final Intent request, final Intent response) {
                String serviceId = (String) request.getExtras().get("serviceId");
                String target = (String) request.getExtras().get("target");

                if (mMyServer != null && mMyServer.isRunning()) {
                    try {
                        mMyServer.stop();
                    } catch (IOException e) {
                        e.printStackTrace();
                    }
                }

                mMyServer = new MyServer();
                mMyServer.setImageData(getResourceData());
                try {
                    mMyServer.start();
                    setResult(response, DConnectMessage.RESULT_OK);
                    Bundle root = response.getExtras();
                    root.putString("uri", "http://localhost:9000/");
                    root.putString("path", "test");
                    response.putExtras(root);
                } catch (IOException e) {
                    MessageUtils.setIllegalDeviceStateError(response, "Cannot start a server.");
                }

                return true;
            }
        });
    }

    @Override
    public String getProfileName() {
        return "mediaStreamRecording";
    }

    public byte[] getResourceData() {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        try {
            AssetManager mgr = getContext().getAssets();
            InputStream in = mgr.open("ic_launcher.png");
            int len;
            byte[] buf= new byte[4096];
            while ((len = in.read(buf)) > 0) {
                out.write(buf, 0, len);
            }
            in.close();
        } catch (IOException e) {
            e.printStackTrace();
        }
        return out.toByteArray();
    }
}
```

`MyMediaStreamRecordingProfile`の写真撮影APIにおいて、Webサーバを起動して、そのURIを返却するようにします。

サンプルなので、MyServerの停止は、行っていません。<br>
一度のアクセスが完了した時点で終了にするなどの処理が必要になります。<br>

また、Webサーバへのアクセスに制限をかけていませんので、指定されたURIにアクセスされた場合にデータを取得されてしまいます。<br>
他のアプリからアクセスされたくない場合には、URLパスにハッシュ値などを含めて類推できないようにする必要があります。

##### MediaStreamRecordingの実行
ContentProviderを利用する場合と同じ操作を行うことで、リソースを取得することが確認できます。

## <a name="section10">10. リソースの取得</a>
プラグインがアプリケーションからリソースを取得する場合に、いくつかの手段があります。

### 10.1. ContentProvider経由でリソースを取得
アプリケーションからマルチパートでデータが送信されてきた場合には、Managerがファイルに保存して、プラグインにURIを送信します。<br>
プラグインはContentProvider経由でリソースを取得します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/sequence_resource_multipart.png">
        <img src="DevicePluginManual/DevicePluginManual200/sequence_resource_multipart.png" border="0" width="480" alt="Android Studio" />
    </a>
</div>

ただし、Managerは、送られてきたリソースをいつまでも保存してはいません。<br>
アクセスが完了してから一定時間経過して時点でリソースを削除します。<br>

後でリソースを使用する場合には、一度プラグイン内にリソースを保存するなどして対応する必要があります。

### 10.2. Webサーバ経由でリソースを取得
アプリケーションからURIが送信されたきた場合には、プラグインはWebサーバ経由でリソースを取得します。

<div>
    <a href="DevicePluginManual/DevicePluginManual200/sequence_resource_web_server.png">
        <img src="DevicePluginManual/DevicePluginManual200/sequence_resource_web_server.png" border="0" width="480" alt="Android Studio" />
    </a>
</div>

### 10.3. MyCanvasProfileの実装
ここでは、Canvasプロファイルを実装しリソースの取得方法について説明します。

1. Canvasプロファイルは、ContentProvider経由もしくはWebサーバ経由で送られてくるリソースへのURIを取得します。<br>
2. 取得したURIを引数にして、MyCanvasActivityを起動します。<br>
3. MyCanvasActivityは、URIからリソースを取得して、画面に表示します。

リソースには、ContentProvider経由、Webサーバ経由のどちらで送られてくるかは、アプリケーション次第なので、ここでは両方に対応します。

##### AndroidManifest.xmlの修正
Webサーバ経由の場合には、通信が発生しますので、パーミッションに`android.permission.INTERNET`を追加します。<br>
また、取得したリソースを画面に表示するためのMyCanvasActivityも追加します。

```xml
<uses-permission android:name="android.permission.INTERNET"/>

...省略...

<!-- Canvas画面 -->
<activity android:name=".MyCanvasActivity"/>
```

##### MyCanvasProfile.java

```java
package com.mydomain.myplugin.profiles;

import android.content.Intent;

import com.mydomain.myplugin.MyCanvasActivity;

import org.deviceconnect.android.message.MessageUtils;
import org.deviceconnect.android.profile.DConnectProfile;
import org.deviceconnect.android.profile.api.DeleteApi;
import org.deviceconnect.android.profile.api.PostApi;
import org.deviceconnect.message.DConnectMessage;

public class MyCanvasProfile extends DConnectProfile {

    public MyCanvasProfile() {

        // POST /gotapi/canvas/drawImage
        addApi(new PostApi() {
            @Override
            public String getAttribute() {
                return "drawImage";
            }

            @Override
            public boolean onRequest(final Intent request, final Intent response) {
                String serviceId = (String) request.getExtras().get("serviceId");
                String mimeType = (String) request.getExtras().get("mimeType");
                String uri = (String) request.getExtras().get("uri");
                Object data = request.getExtras().get("data");
                Integer x = parseInteger(request, "x");
                Integer y = parseInteger(request, "y");
                String mode = (String) request.getExtras().get("mode");

                if (data == null && uri == null) {
                    MessageUtils.setInvalidRequestParameterError(response, "data or uri is not set.");
                    return true;
                }

                // 画像のデータをActivityに送信
                Intent intent = new Intent();
                intent.setClass(getContext(), MyCanvasActivity.class);
                intent.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
                if (uri != null) {
                    intent.putExtra("uri", uri);
                }
                if (data != null) {
                    intent.putExtra("data", (byte[]) data);
                }
                getContext().startActivity(intent);

                // TODO ここでAPIを実装してください. 以下はサンプルのレスポンス作成処理です.
                setResult(response, DConnectMessage.RESULT_OK);
                return true;
            }
        });

        // DELETE /gotapi/canvas/drawImage
        addApi(new DeleteApi() {
            @Override
            public String getAttribute() {
                return "drawImage";
            }

            @Override
            public boolean onRequest(final Intent request, final Intent response) {
                String serviceId = (String) request.getExtras().get("serviceId");

                // TODO ここでAPIを実装してください. 以下はサンプルのレスポンス作成処理です.
                setResult(response, DConnectMessage.RESULT_OK);
                return true;
            }
        });
    }

    @Override
    public String getProfileName() {
        return "canvas";
    }
}
```

MyCanvasProfileを実装します。<br>
送られてきたURIなどの情報をIntentに格納し、MyCanvasActivityを起動します。


##### MyCanvasActivity.java

```java
package com.mydomain.myplugin;

import android.app.Activity;
import android.content.ContentResolver;
import android.content.Intent;
import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.net.Uri;
import android.os.AsyncTask;
import android.os.Bundle;
import android.widget.ImageView;

import java.io.ByteArrayOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.net.HttpURLConnection;
import java.net.URL;

public class MyCanvasActivity extends Activity {

    @Override
    protected void onCreate(final Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_canvas);
        setImage(getIntent());
    }

    @Override
    protected void onNewIntent(final Intent intent) {
        super.onNewIntent(intent);
        setImage(intent);
    }

    private void setImage(final Intent intent) {
        if (intent == null) {
            finish();
        } else {
            AsyncTask<Void, Void, byte[]> task = new AsyncTask<Void, Void, byte[]>() {
                @Override
                protected byte[] doInBackground(final Void... params) {
                    String uri = intent.getStringExtra("uri");
                    if (uri != null) {
                        if (uri.startsWith("content://")) {
                            return getImageFromContentProvider(uri);
                        } else {
                            return getImageFromHttp(uri);
                        }
                    } else {
                        return intent.getByteArrayExtra("data");
                    }
                }

                @Override
                protected void onPostExecute(final byte[] bytes) {
                    if (bytes != null) {
                        setImage(bytes);
                    } else {
                        finish();
                    }
                }
            };
            task.execute();
        }
    }

    private void setImage(final byte[] data) {
        if (data == null) {
            finish();
        } else {
            Bitmap bitmap = BitmapFactory.decodeByteArray(data, 0, data.length);
            if (bitmap != null) {
                ImageView view = (ImageView) findViewById(R.id.image_view);
                view.setImageBitmap(bitmap);
            }
        }
    }

    private byte[] getImageFromContentProvider(final String uri) {
        InputStream in = null;
        try {
            ContentResolver resolver = getContentResolver();
            in = resolver.openInputStream(Uri.parse(uri));
            return readBuffer(in);
        } catch (IOException e) {
            return null;
        } finally {
            if (in != null) {
                try {
                    in.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }

    private byte[] getImageFromHttp(final String uri) {
        InputStream in = null;
        try {
            URL url = new URL(uri);
            HttpURLConnection conn = (HttpURLConnection) url.openConnection();
            conn.setReadTimeout(10000);
            conn.setConnectTimeout(20000);
            conn.setRequestMethod("GET");
            conn.connect();
            int resp = conn.getResponseCode();
            if (resp == HttpURLConnection.HTTP_OK) {
                in = conn.getInputStream();
                return readBuffer(in);
            } else {
                return null;
            }
        } catch (IOException e) {
            return null;
        } finally {
            if (in != null) {
                try {
                    in.close();
                } catch (IOException e) {
                    e.printStackTrace();
                }
            }
        }
    }

    private byte[] readBuffer(final InputStream in) throws IOException {
        ByteArrayOutputStream out = new ByteArrayOutputStream();
        byte[] buf = new byte[4096];
        int len;
        while ((len = in.read(buf)) > 0) {
            out.write(buf, 0, len);
        }
        return out.toByteArray();
    }
}
```

送られてきたIntentからURIを取得して、リソースを表示します。<br>


##### Canvasの実行
MyServiceからCanvasを選択し、POST /gotapi/canvas/drawImage を実行します。<br>
dataで選択したリソース画像が画面に表示されれば成功になります。
