# 目次

* [1\. はじめに](#section1)
* [2\. Device Connect について](#section2)
	* [2.1\. Device Connect対応のProfile](#section2_1)
	* [2.2\. Device Connectへの接続](#section2_2)
	* [2.3\. Device Connectの準備](#section2_3)
* [3\. サンプルアプリケーションの作成](#section3)
	* [3.1\. プロジェクトの作成](#section3_1)
	* [3.2\. Device Connect SDK for Androidのインポート](#section3_2)
	* [3.3\. Device Connectの生存確認](#section3_3)
	* [3.4\. アプリケーション認可](#section3_4)
	* [3.5\. サービス一覧の取得](#section3_5)
	* [3.6\. HOSTのライト操作](#section3_6)
		* [3.6.1\. HOSTのライト点灯](#section3_6_1)
		* [3.6.2\. HOSTのライト消灯](#section3_6_2)
	* [3.7\. 加速度センサーの受信](#section3_7)
		* [3.7.1\. WebSocketの接続](#section3_7_1)
		* [3.7.2\. WebSocketの切断](#section3_7_2)
		* [3.7.3\. 加速度センサーの開始](#section3_7_3)
		* [3.7.4\. 加速度センサーの停止](#section3_7_4)
	* [3.8\. POSTで送信するデータの作成](#section3_8)
		* [3.8.1\. StringEntity](#section3_8_1)
		* [3.8.2\. BinaryEntity](#section3_8_2)
		* [3.8.3\. MultipartEntity](#section3_8_3)
		* [3.8.4\. Canvas Profileを使用して画像を送信](#section3_8_4)

# <a name="section1">1. はじめに</a>

本ドキュメントは、Device Connect APIを用いてAndroidネイティブアプリケーションを開発する手法について解説します。Androidに関する一般的な知識と、Javaに関する一般的な知識を保持している事を前提に解説していきます。

本ドキュメントでは、開発環境としてAndroid Studioを使用します。<br>
Android Studioは、<a href="https://developer.android.com/studio/index.html">こちら</a>からダウンロードを行ってください。<br>


# <a name="section2">2. Device Connect について</a>

Device Connectでは、RESTfulで、命令やデータの送受信が可能です。各処理は、Profileという形でURIが割り振られ、そのURIをJavaやJavaScriptなどで呼び出す事で、処理を行います。

## <a name="section2_1">2.1. Device Connect対応のProfile</a>

Device Connect で提供される Profile は、<a href="https://github.com/DeviceConnect/DeviceConnect-Spec/">DeviceConnect-Spec</a> で定義しています。<br>
上記のサイトとは別にデバイス毎に固有の Profile が定義されることもあります。その場合には、Service Information などの Profile で情報を取得して使用します。

定義されている一部のプロファイルを以下に示します。

|Profile名|説明|
|:---|:---|
|Battery|バッテリーの状態を保持します|
|DeviceOrientation|デバイスの加速度等を取得します。|
|File|デバイスとFileの送信、受信等を行います。|
|Media Player|メディアの再生(音声, 音楽, 動画)を行います。|
|MediaStream Recording|メディアの録音(音声,音楽,動画)を行います。|
|Notification|デバイスに通知(Notification)を行います。|
|Phone|デバイスに電話発信の命令を送ります。|
|Proximity|デバイスと物体との近接状態を取得します。|
|Service Discovery|デバイスの対応Profile一覧を取得します。|
|Setting|デバイスの設定(音量, 画面輝度, 画面スリープ時間等)を行います。|
|Vibration|デバイスをバイブレートする命令を送ります。|

ただし、デバイスによって、使用出来る Profile は変わりますので、ご注意ください。

## <a name="section2_2">2.2. Device Connectへの接続</a>

Android版Device Connectでは、端末内のローカルに起動しているHTTPサーバ(Device Connect Manager)に問い合わせを行う事で、ハードウェアの操作や、情報取得を行う事が可能です。

<a href="ApplicationManual/ApplicationManual/image1.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/image1.png" border="0" width="600" alt="" />
</a>

図1. Device Connect Managerへの問い合わせ

## <a name="section2_3">2.3 Device Connectの準備</a>

### <a name="section2_3_1">2.3.1 DeviceConnect-Androidの取得</a>

githubのDownload ZIPボタンを押下して、ダウンロードしてください。

<a href="ApplicationManual/ApplicationManual/image51.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/image51.png" border="0" width="160" alt="" />
</a>

もしくは、gitコマンドを用いてプロジェクトをチェックアウトしてください。

```xml
$ git clone https://github.com/DeviceConnect/DeviceConnect-Android.git
```

### <a name="section2_3_1">2.3.1 Device Connect Managerのインストール</a>

Android Studio で /DeviceConnect-Android/dConnectManager/dConnectManager にあるプロジェクトを開きます。

<a href="ApplicationManual/ApplicationManual/image44.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/image44.png" border="0" width="400" alt="" />
</a>

<a href="ApplicationManual/ApplicationManual/image45.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/image45.png" border="0" width="200" alt="" />
</a>

appを実行することで、Device Connect Manager がインストールされます。

<a href="ApplicationManual/ApplicationManual/image46.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/image46.png" border="0" width="400" alt="" />
</a>

### <a name="section2_3_2">2.3.2 Device Connect Managerの起動</a>

Device Connect Managerのアイコンを押下して、アプリを起動します。<br>
Device Connect Managerのスイッチを押下して、オンにすることでサーバを起動します。<br>

<a href="ApplicationManual/ApplicationManual/manager01.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/manager01.png" border="0" width="160" alt="" />
</a>

### <a name="section2_3_4">2.3.4 HOSTデバイスプラグインの確認</a>

Device Connect Manager の起動を行うとサービスのリストの中にHOSTが存在することを確認します。

<a href="ApplicationManual/ApplicationManual/manager02.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/manager02.png" border="0" width="160" alt="" />
</a>

以上で、Device Connectを使用するための準備が整いました。<br>
次からサンプルの作成を説明します。

# <a name="section3">3. サンプルアプリケーションの作成</a>

サンプルアプリケーションでは、Device Connect Managerに問い合わせを行い、結果のJSONを取得するサンプルを作成しながら解説をします。

## <a name="section3_1">3.1. プロジェクトの作成</a>

Android Studio の[Start a new Android Studio project]を選択します。

<a href="ApplicationManual/ApplicationManual/studio01.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/studio01.png" border="0" width="480" alt="" />
</a>

Application Name, Company domain、Project locationを入力します。<br>
Project locationはサンプルアプリケーションのソースコードを格納するパスを任意に指定してください。

| 項目 | 設定値 |
|:---|:---|
| Application Name | ExmapleApp |
| Campany domain | android.deviceconnect.org |
| Project location | プロジェクトのパス（任意) |
| Package Name | org.deviceconnect.android.exampleapp |

<a href="ApplicationManual/ApplicationManual/studio02.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/studio02.png" border="0" width="480" alt="" />
</a>

ターゲットとするAndroid SDKバージョンなどは、デフォルトのまま。

<a href="ApplicationManual/ApplicationManual/studio03.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/studio03.png" border="0" width="480" alt="" />
</a>

Empty Activityを選択します。

<a href="ApplicationManual/ApplicationManual/studio04.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/studio04.png" border="0" width="480" alt="" />
</a>

<a href="ApplicationManual/ApplicationManual/studio05.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/studio05.png" border="0" width="480" alt="" />
</a>

Finish ボタンを押下して、プロジェクトを作成します。

## <a name="section3_2">3.2. Device Connect SDK for Androidのインポート</a>
#### <a name="section3_2_1">3.2.1. GitHubアカウントの設定</a>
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

#### <a name="section3_2_2">3.2.2. SDKのインポート</a>

build.gradleに以下の記述をすることで、Device Connect SDK for Androidをインポートします。

```java
android {
	...
	repositories {
	        maven {
	            name = "dConnectSDKForAndroid"
	            /** Configure path of your package repository on Github
	             *  Replace GITHUB_USERID with your/organisation Github userID and REPOSITORY with the repository name on GitHub
	             */
	            url = uri("https://maven.pkg.github.com/DeviceConnect/DeviceConnect-Android")

	            credentials {
	                /**Create github.properties in root project folder file with gpr.usr=GITHUB_USER_ID  & gpr.key=PERSONAL_ACCESS_TOKEN**/
	                username = githubProperties['gpr.usr'] ?: System.getenv("GPR_USER")
	                password = githubProperties['gpr.key'] ?: System.getenv("GPR_API_KEY")
	            }
	        }
	}
}

dependencies {
	implementation 'org.deviceconnect:dconnect-sdk-for-android:2.3.2'
}
```

## <a name="section3_3">3.3. Device Connect Managerの生存確認</a>

Device Connect Managerを使用する前に、生存確認を行います。

Device Connect Managerの生存確認には以下のメソッドを使用します。

> DConnectSDK#availability()

生存確認を行うためのボタンとログを表示するためのTextViewをUIに追加します。

res/layout/activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context="org.deviceconnect.android.exampleapp.MainActivity">

    <Button
        android:id="@+id/btn_availability"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="availability"/>

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        <TextView
            android:id="@+id/text_view_log"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>
    </ScrollView>

</LinearLayout>
```

MainActivity.java

```java
package org.deviceconnect.android.exampleapp;

import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.view.View;
import android.widget.TextView;

import org.deviceconnect.message.DConnectMessage;
import org.deviceconnect.message.DConnectResponseMessage;
import org.deviceconnect.message.DConnectSDK;
import org.deviceconnect.message.DConnectSDKFactory;

public class MainActivity extends AppCompatActivity {

    private DConnectSDK sdk;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        sdk = DConnectSDKFactory.create(getApplicationContext(), DConnectSDKFactory.Type.HTTP);

        findViewById(R.id.btn_availability).setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                sdk.availability(new DConnectSDK.OnResponseListener() {
                    @Override
                    public void onResponse(DConnectResponseMessage response) {
                        if (response.getResult() == DConnectMessage.RESULT_OK) {
                            log("Device Connect Manager is available.");
                        } else {
                            log("Device Connect Manager is unavailable.");
                        }
                    }
                });
            }
        });
    }

    private void log(final String text) {
        runOnUiThread(new Runnable() {
            @Override
            public void run() {
                TextView textView = findViewById(R.id.text_view_log);
                String log = textView.getText() + "\n" + text;
                textView.setText(log);
            }
        });
    }
}
```

サンプルアプリケーションを実行すると以下のような画面が表示されます。<br>
AVAILABILITYボタンを押下することでDevice Connect Managerの生存確認が行えます。

<a href="ApplicationManual/ApplicationManual/example01.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/example01.png" border="0" width="160" alt="" />
</a>

Device Connect Managerが起動している場合には、上記のようなログが表示されます。

もし、Managerが起動していない場合には、以下のAPIで起動します。

> DConnectSDK#startManager(context)
>
> - context: コンテキスト

```java
sdk.startManager(context);
```

このメソッドは、URIスキームを用いてDevice Connect Managerを起動します。<br>
同じ端末にインストールされているDevice Connect Manager以外は起動できません。


## <a name="section3_4">3.4. アプリケーション認可</a>

Device Connect Managerを使用するためには、Managerから認可を行い、アクセストークンを取得する必要があります。

アクセストークンの取得には以下のメソッドを使用します。

> DConnectSDK#authorization(appName, scopes)
>
> - appName: アプリケーション名を指定します。
> - scopes: 使用するプロファイルの一覧を指定します。

アプリケーション認可を実行するためのボタンを追加します。

res/layout/activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    tools:context="org.deviceconnect.android.exampleapp.MainActivity">

    <LinearLayout
        android:orientation="horizontal"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <Button
            android:id="@+id/btn_availability"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="availability"/>

        <Button
            android:id="@+id/btn_authorization"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="authorization"/>

    </LinearLayout>

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="match_parent">
        <TextView
            android:id="@+id/text_view_log"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>
    </ScrollView>

</LinearLayout>
```

追加したボタンにアプリケーション認可を行う処理を追加します。

このサンプルアプリケーションでは、サービス一覧の取得・ライトの操作・加速度センサーの操作を行いますので、アプリケーション認可に渡すスコープには、以下の Profile を指定します。

- serviceDiscovery
- serviceInformation
- light
- deviceOrientation


MainActivity.java

```java
findViewById(R.id.btn_authorization).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        String appName = "ExampleApp";
        String[] scopes = {
                "serviceDiscovery",
                "serviceInformation",
                "light",
                "deviceOrientation"
        };

        sdk.authorization(appName, scopes, new DConnectSDK.OnAuthorizationListener() {
            @Override
            public void onResponse(String clientId, String accessToken) {
                // SDKにアクセストークンを設定
                sdk.setAccessToken(accessToken);
                log("AccessToken=" + accessToken);
            }

            @Override
            public void onError(int errorCode, String errorMessage) {
                log("Failed to authorization. message=" + errorMessage);
            }
        });
    }
});
```

DConnectSDK#authorization(appName, scopes, listener) を呼び出すと以下のようなダイアログが表示されます。<br>
ここで、サンプルアプリケーションが使用する Profile の確認を行い、ユーザから使用許可の認可を受けます。

<a href="ApplicationManual/ApplicationManual/example02.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/example02.png" border="0" width="160" alt="" />
</a>

認可された場合には、以下のようにアクセストークンが取得できます。<br>
取得したアクセストークンは、ストレージなどに保存しておき、DConnectSDKを作り直した時に、DConnectSDKに設定します。<br>
DConnectSDKでは、設定されたアクセストークンで Device Connect Managerにアクセスします。

<a href="ApplicationManual/ApplicationManual/example03.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/example03.png" border="0" width="160" alt="" />
</a>

不正なアクセストークンでAPIにアクセスした場合には、以下のようなエラーが発生します。

```java
DConnectResponseMessage response = sdk.serviceDiscovery();
if (response.getResult() != DConnectMessage.RESULT_OK) {
    ErrorCode errorCode = DConnectMessage.ErrorCode.getInstance(response.getInt("errorCode"));
    switch (errorCode) {
        case AUTHORIZATION:
            // 認可エラー
            break;
        case EXPIRED_ACCESS_TOKEN:
            // 有効期限切れ
            break;
        case EMPTY_ACCESS_TOKEN:
            // アクセストークンがない
            break;
        case SCOPE:
            // スコープにないプロファイルにアクセスされた
            break;
        case NOT_FOUND_CLIENT_ID:
            // クライアントIDが見つからない
            break;
    }
}
```

これらのエラーが発生した場合には、アクセストークンを取得し直す必要があります。<br>

## <a name="section3_5">3.5. サービス一覧の取得</a>

Device Connect Managerに接続されているサービス(デバイス)の一覧を取得します。

サービス一覧の取得には、以下のメソッドを使用します。

> DConnectSDK#serviceDiscovery()

サービス一覧を取得を実行するためのボタンを追加します。

res/layout/activity_main.xml

```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">

    <Button
        android:id="@+id/btn_sevice_discovery"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="serviceDiscovery"/>

</LinearLayout>
```

MainActivity.java

```java
findViewById(R.id.btn_sevice_discovery).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        sdk.serviceDiscovery(new DConnectSDK.OnResponseListener() {
            @Override
            public void onResponse(DConnectResponseMessage response) {
                if (response.getResult() == DConnectMessage.RESULT_OK) {
                    for (Object obj : response.getList("services")) {
                        DConnectMessage service = (DConnectMessage) obj;
                        log("----");
                        log("serviceId: " + service.getString("id"));
                        log("name: " + service.getString("name"));
                    }
                } else {
                    log("Failed to get a services. message=" + response.getString("errorMessage"));
                }
            }
        });
    }
});
```

SERVICEDISCOVERYのボタンを押下することで、Device Connect Managerに接続されているサービスの一覧を取得することができます。

<a href="ApplicationManual/ApplicationManual/example04.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/example04.png" border="0" width="160" alt="" />
</a>

プラグインをインストールしていない状態では、HOSTのみが表示されます。

## <a name="section3_6">3.6. HOSTのライト操作</a>

HOSTに搭載されているライトの操作を行う手順を説明します。

ライトを操作するために、点灯・消灯を行うボタンを追加します。

```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">

    <Button
        android:id="@+id/btn_light_on"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="Light On"/>

    <Button
        android:id="@+id/btn_light_off"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="Light Off"/>

</LinearLayout>
```

<a href="ApplicationManual/ApplicationManual/example05.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/example05.png" border="0" width="160" alt="" />
</a>

### <a name="section3_6_1">3.6.1. ライト点灯</a>

HOSTのライトを点灯します。<br>

ここでは、lightIdを省略していますので、デフォルトのライトが点灯します。

ライト点灯には以下のメソッドを使用します。

> DConnectSDK#post(uri, entity)
>
> - uri: Device Connect ManagerへのリクエストURIを指定します。
> - entity: POSTのBodyに送るエンティティを指定します。不要な場合にはnullを指定します。

MainActivity.java

```java
findViewById(R.id.btn_light_on).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        DConnectSDK.URIBuilder builder = sdk.createURIBuilder();
        builder.setProfile("light");
        builder.setServiceId("Host.f16efda156ed2d91b1a82b6fdbbd30.localhost.deviceconnect.org");

        sdk.post(builder.toString(), null, new DConnectSDK.OnResponseListener() {
            @Override
            public void onResponse(DConnectResponseMessage response) {
                if (response.getResult() == DConnectMessage.RESULT_OK) {
                    log("Success.");
                } else {
                    log("Failed to turn on a light. message=" + response.getString("errorMessage"));
                }
            }
        });
    }
});
```

LIGHT ONボタンを押下することで、Android端末のカメラについているライトが点灯します。<br>

Android端末のライトは、カメラに付随していますので、他のカメラアプリなどとは同時に使用することができませんので、ご注意ください。


### <a name="section3_6_2">3.6.2. ライト消灯</a>

HOSTのライトを消灯します。

ライト消灯には以下のメソッドを使用します。

> DConnectSDK#delete(uri)
>
> - uri: Device Connect ManagerへのリクエストURIを指定します。

MainActivity.java

```java
findViewById(R.id.btn_light_off).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        DConnectSDK.URIBuilder builder = sdk.createURIBuilder();
        builder.setProfile("light");
        builder.setServiceId("Host.f16efda156ed2d91b1a82b6fdbbd30.localhost.deviceconnect.org");

        sdk.delete(builder.toString(), new DConnectSDK.OnResponseListener() {
            @Override
            public void onResponse(DConnectResponseMessage response) {
                if (response.getResult() == DConnectMessage.RESULT_OK) {
                    log("Success.");
                } else {
                    log("Failed to turn off a light. message=" + response.getString("errorMessage"));
                }
            }
        });
    }
});
```

LIGHT OFFボタンを押下することで、点灯していたライトが消灯します。

## <a name="section3_7">3.7. 加速度センサーの受信</a>

HOSTから加速度センサーのイベント受信するためには、WebSocketでDevice Connect Managerと接続する必要があります。

### <a name="section3_7_1">3.7.1. WebSocketの接続</a>

WebSocketを接続するには以下のメソッドを使用します。

> DConnectSDK#connectWebSocket(listener)
>
> - listener: WebSocketの接続・切断などのイベントを受け取るリスナーを指定します。

WebSocketの接続・切断を行うためのボタンを追加します。

```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">

    <Button
        android:id="@+id/btn_websocket_connect"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="Connect"/>

    <Button
        android:id="@+id/btn_websocket_disconnect"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="Disconnect"/>

</LinearLayout>
```

MainActivity.java

```java
findViewById(R.id.btn_websocket_connect).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        sdk.connectWebSocket(new DConnectSDK.OnWebSocketListener() {
            @Override
            public void onOpen() {
                log("Websocket is open.");
            }

            @Override
            public void onClose() {
                log("Websocket is close.");
            }

            @Override
            public void onError(Exception e) {
                log("Websocket is error. e=" + e.getMessage());
            }
        });
    }
});
```

イベント開始後にWebSocketが切断された場合には、同じオリジンで登録されているイベントが全て解除されます。<br>
WebSocketが切断された場合には、再開する場合には再度イベントを登録する必要があります。

オリジンは、デフォルトではアプリのパッケージ名が指定されています。<br>
必要に応じて、DConnectSDK#setOrigin(origin)で変更することができます。


### <a name="section3_7_2">3.7.2. WebSocketの切断</a>

WebSocketを接続した際には、最後に必ずWebSocketを切断する必要があります。

WebSocketを切断するには以下のメソッドを使用します。

> DConnectSDK#disconnectWebSocket()

MainActivity.java

```java
findViewById(R.id.btn_websocket_disconnect).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        sdk.disconnectWebSocket();
    }
});
```

WebSocketを切断せずに終了した場合にはメモリリークになる恐れがありますので、ご注意ください。


### <a name="section3_7_3">3.7.3. 加速度センサーの開始</a>

加速度センサーを受信するには加速度センサーの開始を行う必要があります。

イベントの開始には以下のメソッドを使用します。

> DConnectSDK.addEventListener(uri, listener)
>
> - uri: 開始するイベントへのURI
> - listener: イベントの開始のレスポンス、イベントの受信を行うリスナー。


加速度センサーの開始・停止を行うボタンを追加します。

```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">

    <Button
        android:id="@+id/btn_sensor_on"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="Sensor On"/>

    <Button
        android:id="@+id/btn_sensor_off"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_weight="1"
        android:text="Sensor Off"/>

</LinearLayout>
```

MainActivity.java

```java
findViewById(R.id.btn_sensor_on).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        DConnectSDK.URIBuilder builder = sdk.createURIBuilder();
        builder.setProfile("deviceOrientation");
        builder.setAttribute("onDeviceOrientation");
        builder.setServiceId("Host.f16efda156ed2d91b1a82b6fdbbd30.localhost.deviceconnect.org");
        sdk.addEventListener(builder.build(), new DConnectSDK.OnEventListener() {
            @Override
            public void onMessage(DConnectEventMessage message) {
                log("Event: " + message.toString());
            }

            @Override
            public void onResponse(DConnectResponseMessage response) {
                if (response.getResult() == DConnectMessage.RESULT_OK) {
                    log("Success to add event.");
                } else {
                    log("Failed to add event. message=" + response.getString("errorMessage"));
                }
            }
        });
    }
});
```

イベントが開始されると画面にログが表示されます。


<a href="ApplicationManual/ApplicationManual/example06.png" target="_blank">
    <img src="ApplicationManual/ApplicationManual/example06.png" border="0" width="160" alt="" />
</a>


### <a name="section3_7_4">3.7.4. 加速度センサーの停止</a>

イベントの停止には以下のメソッドを使用します。

> DConnectSDK.removeEventListener(uri)
>
> - uri: 停止するイベントへのURI

MainActivity.java

```java
findViewById(R.id.btn_sensor_off).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        DConnectSDK.URIBuilder builder = sdk.createURIBuilder();
        builder.setProfile("deviceOrientation");
        builder.setAttribute("onDeviceOrientation");
        builder.setServiceId("Host.f16efda156ed2d91b1a82b6fdbbd30.localhost.deviceconnect.org");
        sdk.removeEventListener(builder.toString());
    }
});
```

## <a name="section3_8">3.8. POSTで送信するデータの作成</a>

DConnectSDK#post(uri, entity)でデータを送信する際の第2引数のentityには以下のクラスが指定できます。

- StringEntity
- BinaryEntity
- MultipartEntity

### <a name="section3_8_1">3.8.1. StringEntity</a>

文字列のデータをPOSTのBodyに指定できます。

```java
StringEntity entity = new StringEntity("key=value");

DConnectResponseMessage response = sdk.post(uri, entity);
```
### <a name="section3_8_2">3.8.2. BinaryEntity</a>

バイト配列のデータをPOSTのBodyに指定できます。

```java
byte[] value = { ... };
BinaryEntity entity = new BinaryEntity(value);

DConnectResponseMessage response = sdk.post(uri, entity);
```

### <a name="section3_8_3">3.8.3. MultipartEntity</a>

マルチパートのデータをPOSTのBodyに指定できます。

```java
MultipartEntity data = new MultipartEntity();
data.add("key", new StringEntity("value"));
data.add("data", new FileEntity(new File(path)));

DConnectResponseMessage response = sdk.post(uri, entity);
```

bodyを空で送りたい場合には、entityにnullを指定します。


### <a name="section3_8_4">3.8.4. Canvas Profileを使用して画像を送信</a>

```java
findViewById(R.id.btn_draw_image).setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        DConnectSDK.URIBuilder builder = sdk.createURIBuilder();
        builder.setProfile("canvas");
        builder.setAttribute("drawImage");
        builder.setServiceId("Host.f16efda156ed2d91b1a82b6fdbbd30.localhost.deviceconnect.org");

        MultipartEntity entity = new MultipartEntity();
        entity.add("data", new BinaryEntity(getImage()));

        sdk.post(builder.toString(), entity, new DConnectSDK.OnResponseListener() {
            @Override
            public void onResponse(DConnectResponseMessage response) {
                if (response.getResult() == DConnectMessage.RESULT_OK) {
                    log("Success to send image.");
                } else {
                    log("Failed to send image. message=" + response.getString("errorMessage");
                }
            }
        });
    }
});
```

assetsフォルダから画像のバイナリデータを取得します。

```java
private byte[] getImage() {
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    byte[] buf = new byte[1024];
    try {
        int len;
        InputStream in = getAssets().open("ic_launcher.png");
        while ((len = in.read(buf)) > 0) {
            out.write(buf, 0, len);
        }
        in.close();
    } catch (IOException e) {
        // ignore.
    }
    return out.toByteArray();
}
```
