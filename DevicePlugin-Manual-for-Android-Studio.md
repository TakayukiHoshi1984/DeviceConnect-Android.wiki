
##目次
* [1\.    はじめに](#section1)
 * [1.1\. 本チュートリアルで開発するもの](#section1_1)
 * [1.2\. Device Connectとの連携](#section1_2)
* [2\. 開発環境の構築](#section2)
 * [2.1\. Android Studioのダウンロード](#section2_1)
* [3\. デバイスプラグインの作成](#section3)
 * [3.1\. Androidプロジェクトの作成](#section3_1)
 * [3.2\. dConnectDevicePluginSDKとdConnectSDKForAndroidの追加](#section3_2)
 * [3.3\. Edit Configurationsを設定する](#section3_3)
 * [3.4\. DConnectMessageServiceProviderの実装](#section3_4)
 * [3.5\. deviceplugin.xmlのフォーマット](#section3_5)
 * [3.6\. DConnectMessageServiceの実装](#section3_6)
 * [3.7\. 各プロファイルの実装とDConnectMessgeServiceへの追加](#section3_7)
 * [3.8\. Service Discovery プロファイルの実装](#section3_8)
 * [3.9\. Systemプロファイルの実装](#section3_9)
 * [3.10\. プロファイルの追加](#section3_10)
 * [3.11\. 設定画面の作成](#section3_11)
 * [3.12\. Fragmentの作成](#section3_12)
 * [3.13\. インポート文の選択](#section3_13)
* [4\. デバイスプラグインの動作確認](#section4)
 * [4.1\. デバッグ画面の表示](#section4_1)
 * [4.1\. デバイスの検索](#section4_2)
 * [4.2\. Profileの実行](#section4_3)
* [5\. APPENDIX](#section5)
 * [5.1\. 非同期の処理について](#section5_1)
 * [5.2\. イベント処理について](#section5_2)

## <a name="section1">1.はじめに
Device Connectシステムは、マルチOS、マルチプラットフォームのランタイム環境上において、スマートデバイスと接続するためのAPI (RESTful) を提供します。
これにより、スマートデバイスとの接続方法・連携方法の利便性を向上することを目的としています。
 Device Connectシステムが提供する機能一覧は以下の通りです。

- 連携可能な周辺機器一覧を表示する機能を提供
- 接続I/F（Bluetooth, BLE, Wi-Fi, NFC）の違いのわかりにくさを解消
- 機器プロファイルによる統一的なAPIの提供

本書は、Device Connect Managerとスマートデバイスを接続するためのデバイスプラグイン（Android版）を作成するためのチュートリアルです。

<a href="DevicePluginManual/image1.png" target="_blank">
<img src="DevicePluginManual/image1.png" border="0"
 width="251" alt="" /></a>

### <a name="section1_1">1.1 本チュートリアルで開発するもの
本チュートリアルでは、

- ServiceDiscoveryProfile
- SystemProfile
- を用いた簡単なデバイスプラグインのサンプルを作成します。

2つのプロファイルを組み込んだサンプルに必要なソースコードは、以下により構成されます。

- ExampleDeviceProvider.java
(RESTfulの処理をDevice Connect経由で受け取るBroadcast Receiver)
- ExampleDeviceService.java
 (受け取った処理を行うService)
- ExampleServiceDiscoveryProfile.java
(ServiceDeiscorveryProfileの処理を記述)
- ExampleSystemProfile.java
(SystemProfileの処理を記述)


### <a name="section1_2">1.2 Device Connectとの連携
Android版のデバイスプラグインとDevice Connect Managerとは、Intentを通して連携します。Intentは、デバイスプラグインのBroadcast Receiverが取得し、Serviceに受け渡します。Serviceから、各種Profileの処理を呼び出し、Intentで指示のあった処理を行い、Device Connect Managerに結果を返信します。

<a href="DevicePluginManual/image2.png" target="_blank">
<img src="DevicePluginManual/image2.png" border="0"
 width="481" alt="" /></a>

<a href="DevicePluginManual/image3.png" target="_blank">
<img src="DevicePluginManual/image3.png" border="0"
 width="481" alt="" /></a>

## <a name="section2">2. 開発環境の構築
Device Connectを使用するために必要な手順について説明します。

### <a name="section2_1">2.1 Android Studioのダウンロード
このマニュアルでは、Android Studioを使用します。
<a href="http://developer.android.com/sdk/index.html">こちら</a>のからダウンロードを行ってください。<br>

## <a name="section3">3. デバイスプラグインの作成
### <a name="section3_1">3.1 Androidプロジェクトの作成
*AndroidStudio*の[Start a new Android Studio project]を選択します。

<a href="DevicePluginManual/image45.png" target="_blank">
<img src="DevicePluginManual/image45.png" border="0"
 width="406" alt="" /></a>

Application Name, Project Name, Package Nameを入力します。

|項目|設定値|
|:---|:---|
|Application Name|DevicePluginTestApp|
|Project Name|DevicePluginTestApp|
|Package Name|com.mycompany.deviceplugin|
|Minimum Required SDK|Android 4.2|

[Package name]を編集する場合は、以下の[Edit]を選択することで編集できるようになります。<br>

<a href="DevicePluginManual/image46.png" target="_blank">
<img src="DevicePluginManual/image46.png" border="0"
 width="543" alt="" /></a>

<a href="DevicePluginManual/image47.png" target="_blank">
<img src="DevicePluginManual/image47.png" border="0"
 width="543" alt="" /></a><br>

今回は、Activityがメインではないので、[Add No Activity]を選択してください。<br>

<a href="DevicePluginManual/image48.png" target="_blank">
<img src="DevicePluginManual/image48.png" border="0"
 width="543" alt="" /></a><br>

ここまでCreate New Projectに従ってプロジェクトを作成するとプロジェクトが作成されます。


### <a name="section3_2">3.2 dConnectDevicePluginSDKとdConnectSDKForAndroidの追加

AndroidStudioのGradle Scriptの欄から「build.gradle」を開き以下のような内容に変更します。

 build.gradle

 ```gradle
 apply plugin: 'com.android.application'

android {
    compileSdkVersion 21
    buildToolsVersion "21.1.1"

    defaultConfig {
        applicationId "com.example.androidappsample"
        minSdkVersion 17
        targetSdkVersion 21
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
}

repositories {
    maven { url 'http://raw.github.com/DeviceConnect/DeviceConnect-Android/master/dConnectSDK/dConnectSDKForAndroid/repository/' }
    maven { url 'http://raw.github.com/DeviceConnect/DeviceConnect-Android/master/dConnectDevicePlugin/dConnectDevicePluginSDK/repository' }
}

dependencies {
    configurations {
        all*.exclude group: 'com.android.support', module: 'support-v4'
    }
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:appcompat-v7:21.0.3'
    compile 'org.deviceconnect:dconnect-sdk-for-android:1.0.0'
    compile 'org.deviceconnect:dconnect-device-plugin-sdk:1.0.0'
}
 ```

 settings.gradleで追加したdconnect-sdk-for-androidをappのbuild.gradle内のdependenciesタグ内に追加する点のみ修正を加えます。
 configurationタグによって、support-v4ライブラリの重複を防ぐための処理を追加しています。<br>
 GradleScriptを編集すると、Gradleをビルドするかどうかを尋ねられるので、「Sync Now」でGradleをビルドします。


GradleScriptのビルドに成功するとdconnect-device-plugin-sdkとdconnect-sdk-for-androidがインポートされます。


<a href="DevicePluginManual/image54.png" target="_blank">
<img src="DevicePluginManual/image54.png" border="0"
 width="744" alt="" /></a>

### <a name="section3_3">3.3 Edit Configurationsを設定する
今回作成するAndroidアプリは、Activityが必要ないタイプのため、Edit ConfigurationでActivityが起動しないように設定する必要がある。
以下の[app]を選択し、[Edit Configurations...]を選択する。<br>

<a href="DevicePluginManual/image55.png" target="_blank">
<img src="DevicePluginManual/image55.png" border="0"
 width="257" alt="" /></a><br>

[app]を選択し、[Do not launch Activity]を選択します。
その状態でOKを押せば完了です。<br>

<a href="DevicePluginManual/image56.png" target="_blank">
<img src="DevicePluginManual/image56.png" border="0"
 width="537" alt="" /></a>


### <a name="section3_4">3.4 DConnectMessageServiceProviderの実装
DConnectMessageServiceProviderは、Device Connect Managerからの通知を受け付けるための機能になります。

<a href="DevicePluginManual/image16.png" target="_blank">
<img src="DevicePluginManual/image16.png" border="0"
 width="360" alt="" /></a>

パッケージを選択し(com.mycompany.deviceplugin)、ショートカットメニューで、[New]-[Java Class]を選択します。

<a href="DevicePluginManual/image57.png" target="_blank">
<img src="DevicePluginManual/image57.png" border="0"
 width="721" alt="" /></a>

<a href="DevicePluginManual/image58.png" target="_blank">
<img src="DevicePluginManual/image58.png" border="0"
 width="353" alt="" /></a>

DConnectMessageServiceProviderでは、以下のメソッドを実装する必要があります。

```java
Class<Service> getServiceClass()
```

このメソッドで返却したサービスにdConnectMessageから送られてきたメッセージが通知されます。

ExampleDeviceServiceProvider.java

```java
package com.mycompany.deviceplugin;

import android.app.Service;
import org.deviceconnect.android.message.DConnectMessageServiceProvider;

public class ExampleDeviceServiceProvider<T extends Service> extends DConnectMessageServiceProvider<Service> {
    @SuppressWarnings("unchecked")
    @Override
    protected Class<Service> getServiceClass() {
        Class<? extends Service> clazz = (Class<? extends Service>) ExampleDeviceService.class;
        return (Class<Service>) clazz;
    }
}
```

また、デバイスプラグインがDevice Connect Managerから送られてくるIntentを取得できるように、AndroidManifest.xmlのapplicationタグ内にreceiverタグを追加してください。

AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.mycompany.deviceplugin">

    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >

        <!-- Device Connect Example Device Plugin Provider. -->
        <receiver android:name=".ExampleDeviceServiceProvider" >
            <meta-data
                android:name="org.deviceconnect.android.deviceplugin"
                android:resource="@xml/deviceplugin" />

            <intent-filter>
                <action android:name="org.deviceconnect.action.GET" />
                <action android:name="org.deviceconnect.action.PUT" />
                <action android:name="org.deviceconnect.action.POST" />
                <action android:name="org.deviceconnect.action.DELETE" />
            </intent-filter>
        </receiver>
        <!-- 再起動用のServcie. -->
        <service
            android:name="org.deviceconnect.android.message.DConnectLaunchService"
            android:exported="true" >
            <meta-data
                android:name="org.deviceconnect.android.deviceplugin"
                android:value="enable" />
        </service>

        <!-- Local OAuth -->
        <activity
            android:name="org.deviceconnect.android.localoauth.activity.ConfirmAuthActivity"
            android:excludeFromRecents="true" >
        </activity>
        <activity android:name="org.deviceconnect.android.localoauth.activity.AccessTokenListActivity" >
        </activity>

        <service
            android:name="org.deviceconnect.android.localoauth.LocalOAuth2Service"
            android:exported="false" >
        </service>
    </application>

</manifest>
```

タグ内のmeta-dataタグのname属性に『org.deviceconnect.android.deviceplugin』が設定されている場合にデバイスプラグインとして処理が行われます。この定義がない場合にはDevice Connect Managerは処理を行わないので、充分に留意する事してください。

また、タグ内のIntent-filterタグに記述されたActionそれぞれがHTTPメソッドのGET, PUT, POST, DELETEに対応しており、これらの項目の有無によって、特定のHTTPメソッドのメッセージのみ受け取る様に設定できます:

- org.deviceconnect.action.GET
- org.deviceconnect.action.PUT
- org.deviceconnect.action.POST
- org.deviceconnect.action.DELETE

サービスを動作させるためのdeviceplugin.xmlをres/xml以下に作成してください。
そのために、まずはresにxmlディレクトリを作成します。<br>

<a href="DevicePluginManual/image60.png" target="_blank">
<img src="DevicePluginManual/image60.png" border="0"
 width="593" alt="" /></a>
 <br><br>

<a href="DevicePluginManual/image62.png" target="_blank">
<img src="DevicePluginManual/image62.png" border="0"
 width="481" alt="" /></a><br>

 次に、deviceplugin.xmlを作成します。<br>

<a href="DevicePluginManual/image63.png" target="_blank">
<img src="DevicePluginManual/image63.png" border="0"
 width="545" alt="" /></a><br>
<a href="DevicePluginManual/image64.png" target="_blank">
<img src="DevicePluginManual/image64.png" border="0"
 width="478" alt="" /></a><br>
 <a href="DevicePluginManual/image66.png" target="_blank">
<img src="DevicePluginManual/image66.png" border="0"
 width="338" alt="" /></a><br>

deviceplugin.xmlを開き、以下の記述を追加してください。

deviceplugin.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<deviceplugin-provider xmlns:android="http://schemas.android.com/apk/res/android">
	<profile name="servicediscovery" />
    <profile name="system" />
</deviceplugin-provider>
```

deviceplugin.xmlには、デバイスプラグインで使用するプロファイルの一覧を指定します。
ここに宣言されているプロファイルは使用することができないので、注意してください。


### <a name="section3_5">3.5 deviceplugin.xmlのフォーマット
deviceplugin.xmlは、デバイスプラグインで使用するプロファイルを指定します。
ここで指定したプロファイル以外はアクセスできません。

また、nameタグやdescriptionタグでは、プロファイルの名前や詳細説明を定義します。
独自拡張プロファイルを追加した場合には、これらのタグの追加も行ってください。
タグが無かった場合には、認証画面においてプロファイルの名前がそのまま表示されてしまい分かりづらくなります。

独自拡張していないDevice Connectで定義されているプロファイルについては、システムがタイトルや詳細説明をもっているので、新たに定義する必要はありません。

|タグ|属性|例|子タグ|説明|
|:--|:--|:--|:---|:--|
|profile|||name description|デバイスプラグインで使用するプロファイルを定義します。独自プロファイルなどを定義したときもこのタグを追加する必要があります。|
||name|system||プロファイル名を定義します。|
|name||||認証ダイアログに表示するタイトル名を定義します。ただし、Device Connectで標準化しているプロファイルについては、システム側でタイトル名や説明が定義されているので、ここで追加する必要はありません。|
||lang|ja||言語指定を行います。BCP-47にある言語タグ多言語対応を行うために、言語ごとにタイトルを設定することができます。端末側が要求する言語が定義されていなかった場合は、最初に見つかったnameタグのタイトルを表示します。|
|description||||プロファイルの詳細説明を定義します。ただし、Device Connectで標準化しているプロファイルについては、システム側でタイトル名や説明が定義されているので、ここで追加する必要はありません。|
||lang|ja||言語指定を行います。BCP-47にある言語タグ多言語対応を行うために、言語ごとに詳細説明を設定することができます。端末側が要求する言語が定義されていなかった場合は、最初に見つかったdescriptionタグの詳細を表示します。|

```xml
<?xml version="1.0" encoding="UTF-8"?>
<deviceplugin-provider xmlns:android="http://schemas.android.com/apk/res/android" >

    <profile name="my_profile">
        <name lang="ja-JP">日本語</name>
        <description lang="ja-JP">日本語の説明</description>
        <name lang="en-US">English</name>
        <description lang="en-US">English explain</description>
    </profile>
    <profile name="servicediscovery" />
    <profile name="serviceinformation" />
    <profile name="system" />
    <profile name="file" />
    <profile name="mediastream_recording" />
    <profile name="setting" />
    <profile name="camera" />

</deviceplugin-provider>
```


### <a name="section3_6">3.6 DConnectMessageServiceの実装
DConnectMessageServiceは、Device Connect Managerから送られてきたDConnectメッセージを処理するためのサービスです。

<a href="DevicePluginManual/image20.png" target="_blank">
<img src="DevicePluginManual/image20.png" border="0"
 width="481" alt="" /></a>


新規でjavaのクラスを作成します。

<a href="DevicePluginManual/image68.png" target="_blank">
<img src="DevicePluginManual/image68.png" border="0"
 width="679" alt="" /></a>


<a href="DevicePluginManual/image67.png" target="_blank">
<img src="DevicePluginManual/image67.png" border="0"
 width="353" alt="" /></a>

このクラスを実装することでデバイスプラグインを動作させる事が出来ます。

ExampleDeviceService.java

```java
package com.mycompany.deviceplugin;

import org.deviceconnect.android.message.DConnectMessageService;
import org.deviceconnect.android.profile.ServiceDiscoveryProfile;
import org.deviceconnect.android.profile.ServiceInformationProfile;
import org.deviceconnect.android.profile.SystemProfile;

/**
 * サンプルのdConnectメッセージサービス実装クラス.
 * @author docomo
 */
public class ExampleDeviceService extends DConnectMessageService {
    @Override
    public void onCreate() {
        super.onCreate();
    }

    @Override
    protected SystemProfile getSystemProfile() {
        return new ExampleSystemProfile();
    }

    @Override
    protected ServiceInformationProfile getServiceInformationProfile() {
        return new ServiceInformationProfile(this){};
    }

    @Override
    protected ServiceDiscoveryProfile getServiceDiscoveryProfile() {
        return new ExampleServiceDiscoveryProfile();
    }

}
```

そして、ExampleDeviceServiceを動作させるために、applicationタグ内にserviceタグを追加します。

AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.mycompany.deviceplugin">

    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >

        <!-- Device Connect Example Device Plugin Provider. -->
        <receiver android:name=".ExampleDeviceServiceProvider" >
            <meta-data
                android:name="org.deviceconnect.android.deviceplugin"
                android:resource="@xml/deviceplugin" />

            <intent-filter>
                <action android:name="org.deviceconnect.action.GET" />
                <action android:name="org.deviceconnect.action.PUT" />
                <action android:name="org.deviceconnect.action.POST" />
                <action android:name="org.deviceconnect.action.DELETE" />
            </intent-filter>
        </receiver>

        <service
            android:name=".ExampleDeviceService"
            android:exported="false" >
        </service>

        <!-- 再起動用のServcie. -->
        <service
            android:name="org.deviceconnect.android.message.DConnectLaunchService"
            android:exported="true" >
            <meta-data
                android:name="org.deviceconnect.android.deviceplugin"
                android:value="enable" />
        </service>

        <!-- Local OAuth -->
        <activity
            android:name="org.deviceconnect.android.localoauth.activity.ConfirmAuthActivity"
            android:excludeFromRecents="true" >
        </activity>
        <activity android:name="org.deviceconnect.android.localoauth.activity.AccessTokenListActivity" >
        </activity>

        <service
            android:name="org.deviceconnect.android.localoauth.LocalOAuth2Service"
            android:exported="false" >
        </service>
    </application>

</manifest>

```

### <a name="section3_7">3.7 各プロファイルの実装とDConnectMessgeServiceへの追加
各デバイスプラグインで対応するプロファイルを実装して、DConnectMessageServiceに追加することでデバイスとDevice Connect Managerの間の通信を行うことができるようになります。

<a href="DevicePluginManual/image23.png" target="_blank">
<img src="DevicePluginManual/image23.png" border="0"
 width="481" alt="" /></a>

各プロファイルの実装は、DConnectProfileを継承して作成することになります。
ベースクラスがこれらのメソッドの処理を実装しており、サブクラスでは各APIに対応した "on + HTTPメソッド名 + Attribute名" の関数を必要に応じてオーバーライドするようになっています。
Attributeの判定などは全てベースクラスが行います。

また、返り値のbooleanがtrueの場合には、引数にあるresponseを即座にDevice Connect Managerに返却するが、falseの場合には返却処理は行わないので、デバイスプラグイン側で明示的に返却する必要があります。
非同期の処理を行いたい場合などはfalseを返して、別スレッドで処理した後にresponseを返却します。

DConnectで定義してあるプロファイルは、DConnectProfileを継承した以下のクラスがあります。

- BatteryProfile
- ConnectProfile
- DeviceOrientationProfile
- FileDescriptorProfile
- FileProfile
- MediaPlayerProfile
- MediaStreamRecordingProfile
- NotificationProfile
- PhoneProfile
- ProximityProfile
- ServiceDiscoveryProfile
- ServiceInformationProfile
- SettingsProfile
- SystemProfile
- VibrationProfile

これらのクラスを継承して、各デバイスプラグインの処理を実装してください。

### <a name="section3_8">3.8 Service Discovery プロファイルの実装
Service Discovery プロファイルは、Device Connect Managerにデバイスの有無を通知するためのプロファイルになります。
このプロファイルが実装されていないデバイスプラグインは動作しません。

<a href="DevicePluginManual/image69.png" target="_blank">
<img src="DevicePluginManual/image69.png" border="0"
 width="353" alt="" /></a>

このプロファイルは、ServiceDiscoveryProfileクラスを継承して以下のようなクラスを実装します。

ExampleServiceDiscoveryProfile.java

```java
package com.mycompany.deviceplugin;

import android.content.Intent;
import android.os.Bundle;

import org.deviceconnect.android.profile.ServiceDiscoveryProfile;
import org.deviceconnect.message.intent.message.IntentDConnectMessage;

import java.util.ArrayList;
import java.util.List;

/**
 * Service Discovery プロファイルの実装クラス.
 * @author docomo
 */
public class ExampleServiceDiscoveryProfile extends ServiceDiscoveryProfile {
    /** サンプルのサービスID. */
    private static final String SERVICE_ID = "example_service_id";

    /** サンプルのデバイス名. */
    private static final String DEVICE_NAME = "Example Device";

    /**
     * Service Discoveryプロファイル.
     * [/servicediscovery]に対応するメソッド.
     * @param request リクエスト
     * @param response レスポンス
     * @return 即座に返却する場合はtrue, 非同期に返却する場合はfalse
     */
    @Override
    public boolean onGetServices(final Intent request, final Intent response) {
        List<Bundle> services = new ArrayList<Bundle>();
        Bundle service = new Bundle();
        setId(service, SERVICE_ID);
        setName(service, DEVICE_NAME);
        setType(service, NetworkType.WIFI);
        setOnline(service, true);
        services.add(service);
        setServices(response, services.toArray(new Bundle[services.size()]));
        setResult(response, IntentDConnectMessage.RESULT_OK);
        return true;
    }
}
```

サービスIDは、デバイスプラグインの中でデバイスを識別・管理するためのIDとなります。
このサンプルでは、IDを文字列「example_service_id」としているが実際のデバイスプラグインでは、デバイスを一意に識別できるようなIDを指定してください。

### <a name="section3_9">3.9 Systemプロファイルの実装
System Profileでは、サポートしているプロファイルの一覧などをDevice Connect Managerに返却します。

<a href="DevicePluginManual/image70.png" target="_blank">
<img src="DevicePluginManual/image70.png" border="0"
 width="353" alt="" /></a>

サポートしているプロファイルは、次の章のaddProfile操作を行う場所で追加したProfileの名前を自動で追加します。そのため、ExampleSystemProfileでは、addProfile()した情報を受け取るためにコンストラクタでDConnectProfileProviderを渡さなければいけません。
そのプロファイルを返却する処理はベースクラスであるSystemProfileクラスが行うため、このクラスではコンストラクタを用意する以外、特にすることはありません。
なお、DConnectMessageServiceはDConnectProfileProviderのインタフェースを実装しています。
getSettingActivity()のSettingActivityクラスは、この時点でエラーが出るが、のちの章で作成するためそのままとしておきます。

ExampleSystemProfile.java

```java
package com.mycompany.deviceplugin;

import android.app.Activity;
import android.content.Intent;
import android.os.Bundle;

import org.deviceconnect.android.profile.DConnectProfileProvider;
import org.deviceconnect.android.profile.SystemProfile;

/**
 * System プロファイル実装クラス.
 *
 * @author docomo
 */
public class ExampleSystemProfile extends SystemProfile {

    @Override
    protected Class<? extends Activity> getSettingPageActivity(Intent request, Bundle param) {
        return SettingActivity.class;
    }
}
```

### <a name="section3_10">3.10 プロファイルの追加
デバイスプラグインがサポートするプロファイルは、DConnectMessageServiceProvider#addProfile(DConnectProfile)で明示的に追加する必要があります。

重い処理を行う場合にはDConnectMessageServiceを使用し、別スレッドを使用するべきで、また上記で説明したようにデバイスプラグインの中でデータを使い回したい場合などもDConnectMessageServiceを使用するべきです。

ExampleDeviceService.java

```java
package com.mycompany.deviceplugin;

import org.deviceconnect.android.message.DConnectMessageService;
import org.deviceconnect.android.profile.ServiceDiscoveryProfile;
import org.deviceconnect.android.profile.ServiceInformationProfile;
import org.deviceconnect.android.profile.SystemProfile;

/**
 * サンプルのdConnectメッセージサービス実装クラス.
 * @author docomo
 */
public class ExampleDeviceService extends DConnectMessageService {
    @Override
    public void onCreate() {
        super.onCreate();
    }

    @Override
    protected SystemProfile getSystemProfile() {
        return new ExampleSystemProfile();
    }

    @Override
    protected ServiceInformationProfile getServiceInformationProfile() {
        return new ServiceInformationProfile(this){};
    }

    @Override
    protected ServiceDiscoveryProfile getServiceDiscoveryProfile() {
        return new ExampleServiceDiscoveryProfile();
    }

}
```

### <a name="section3_11">3.11 設定画面の作成
Device Connectで対応する周辺機器は、スマートフォンと接続する作業だけでも手間のかかる物があります。
そのため、Device Connectでは、それらの操作をサポートするページを作成する必要があります。
ここでは、そのページを簡単に生成するサンプルの作成方法について説明します。

「SettingActivity.java」を作成します。

作成するクラスで、DConnectSettingPageFragmentActivityというクラスを継承し、実装しなければいけないメソッドを実装します。
そのメソッドの中に、以下のような記述をしてください。

- getPageCount()
	- 作成する設定画面のページ数を指定します。
- createPage()
	- 表示するFragmentを設定します。
	- positionには現在表示しているページ数が渡されてくるため、それをBundleなどによってFragmentへ渡します。

この状態で、まだMyFragmentを作成していないためにエラーメッセージが表示されるが、そのままとしておきます。

SettingActivity.java

```java
package com.mycompany.deviceplugin;

import android.os.Bundle;
import android.support.v4.app.Fragment;

import org.deviceconnect.android.ui.activity.DConnectSettingPageFragmentActivity;

public class SettingActivity extends DConnectSettingPageFragmentActivity {
    /**
     * 設定画面のページ数.
     * @return ページ数
     */
    @Override
    public int getPageCount() {
        return 3;
    }

    /**
     * 設定画面のページ.
     * @param position 表示するページ
     * @return 表示するFragment
     */
    @Override
    public Fragment createPage(int position) {
        Bundle b = new Bundle();
        b.putInt("position", position);
        MyFragment f = new MyFragment();
        f.setArguments(b);
        return f;
    }
}
```

この設定画面用ActivityをAndroidManifest.xmlに追加します。

AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.mycompany.deviceplugin">

    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >

        <!-- Device Connect Example Device Plugin Provider. -->
        <receiver android:name=".ExampleDeviceServiceProvider" >
            <meta-data
                android:name="org.deviceconnect.android.deviceplugin"
                android:resource="@xml/deviceplugin" />

            <intent-filter>
                <action android:name="org.deviceconnect.action.GET" />
                <action android:name="org.deviceconnect.action.PUT" />
                <action android:name="org.deviceconnect.action.POST" />
                <action android:name="org.deviceconnect.action.DELETE" />
            </intent-filter>
        </receiver>

        <service
            android:name=".ExampleDeviceService"
            android:exported="false" >
        </service>

        <!-- 再起動用のServcie. -->
        <service
            android:name="org.deviceconnect.android.message.DConnectLaunchService"
            android:exported="true" >
            <meta-data
                android:name="org.deviceconnect.android.deviceplugin"
                android:value="enable" />
        </service>

        <!-- Local OAuth -->
        <activity
            android:name="org.deviceconnect.android.localoauth.activity.ConfirmAuthActivity"
            android:excludeFromRecents="true" >
        </activity>
        <activity android:name="org.deviceconnect.android.localoauth.activity.AccessTokenListActivity" >
        </activity>

        <service
            android:name="org.deviceconnect.android.localoauth.LocalOAuth2Service"
            android:exported="false" >
        </service>
        <activity
            android:name=".SettingActivity"
            android:theme="@android:style/Theme.DeviceDefault.Light.DarkActionBar" >

        </activity>
    </application>

</manifest>
```

### <a name="section3_12">3.12 Fragmentの作成
次に、説明画面として表示するFragmentであるMyFragmentを作成します。


<a href="DevicePluginManual/image75.png" target="_blank">
<img src="DevicePluginManual/image75.png" border="0"
 width="353" alt="" /></a>

Fragmentの作成は、通常のFragment作成と同じため、ここでは省略します。
ここでは、単純にViewの文字列を切り替えるだけのサンプルを作成します。
layoutファイルとして、fragment.xmlを作成します。
まず、layoutディレクトリを作成します。

<a href="DevicePluginManual/image71.png" target="_blank">
<img src="DevicePluginManual/image71.png" border="0"
 width=300" alt="" /></a><br>

<a href="DevicePluginManual/image72.png" target="_blank">
<img src="DevicePluginManual/image72.png" border="0"
 width=239" alt="" /></a><br>

次に、layoutディレクトリにfragment.xmlを作成します。

<a href="DevicePluginManual/image73.png" target="_blank">
<img src="DevicePluginManual/image73.png" border="0"
 width="281" alt="" /></a><br>

<a href="DevicePluginManual/image74.png" target="_blank">
<img src="DevicePluginManual/image74.png" border="0"
 width="413" alt="" /></a><br>


fragment.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical" >

<TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="30sp"
        android:id="@+id/text"/>
</LinearLayout>
```


MyFragment.java

```java
package com.mycompany.deviceplugin;

import android.os.Bundle;
import android.support.v4.app.Fragment;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.TextView;

public class MyFragment extends Fragment {
    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {

        Bundle args = getArguments();
        int position = args.getInt("position", -1);
        View root = inflater.inflate(R.layout.fragment, container, false);
        TextView view = (TextView) root.findViewById(R.id.text);
        position++;
        view.setText("Fragment : " + position);
        return root;
    }
}
```




###  <a name="section3_13">3.13 インポート文の選択
　Fragmentクラスなど、自動インポートする際に、同じクラス名が見つかってしまった場合は、手動でインポートを行う必要がある。
まず、インポートするクラスにカーソルを合わる。
そして、[option] + [Enter]を押す。<br>

<a href="DevicePluginManual/image77.png" target="_blank">
<img src="DevicePluginManual/image77.png" border="0"
 width="439" alt="" /></a><br>

すると、見つかったクラス名の一覧が表示されるので、インポートするクラス名を選択する。<br>

<a href="DevicePluginManual/image78.png" target="_blank">
<img src="DevicePluginManual/image78.png" border="0"
 width="590" alt="" /></a><br>

設定画面の起動は、/system/device/wakeupによって起動することができます。
詳しくは、仕様書を確認してください。


## <a name="section4">4. デバイスプラグインの動作確認
### <a name="section4_1">4.1デバッグ画面の表示
DeviceConnectManagerでは、デバイスプラグインのデバッグ用のUIを持っているが、デフォルトではその画面を表示できないようになっています。
これからの節を進めていく上では、まずデバッグ用のUIを表示するため、dConnectManagerのAndroidManifest.xmlの21行目のactivityタグを以下のようにし、

```xml
        <!-- dConnect Manager設定画面用Activity. -->
        <activity
            android:name="org.deviceconnect.android.manager.setting.SettingActivity"
            android:theme="@android:style/Theme.DeviceDefault.Light.DarkActionBar">
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />

                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />

                <data
                    android:host="start"
                    android:path="/"
                    android:scheme="dconnect" />
            </intent-filter>
        </activity>
```

50行目のactivityタグを以下のようにしてください。

```xml
        <!-- dConnect Managerデバック用Activity. -->
        <activity
            android:name="org.deviceconnect.android.manager.setting.ReqResDebugActivity"
            android:label="@string/app_name"
            android:screenOrientation="portrait"
            android:windowSoftInputMode="adjustPan" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```

この状態でdConnectManager(DeviceConnectManager)をAndroid端末にインストールすることによって、デバッグ用のUIを表示することができます。


### <a name="section4_2">4.2デバイスの検索
Device Connect Managerがインストールされている端末にDevicePluginTestAppをインストールします。

<a href="DevicePluginManual/image35.png" target="_blank">
<img src="DevicePluginManual/image35.png" border="0"
 width="151" alt="" /></a>

アイコンを押下することでDevice Connect Managerのテストアプリが起動します。
Device Connect Managerを起動して、虫眼鏡ボタンを押下してください。

<a href="DevicePluginManual/image36.png" target="_blank">
<img src="DevicePluginManual/image36.png" border="0"
 width="320" alt="" /></a>

Responseに "id": example_service_id.************ のデータが含まれていれば、Device Connect Managerとデバイスプラグインが接続されたことが確認できます。

<a href="DevicePluginManual/image37_1.png" target="_blank">
<img src="DevicePluginManual/image37_1.png" border="0"
 width="320" alt="" /></a>

<a href="DevicePluginManual/image37_2.png" target="_blank">
<img src="DevicePluginManual/image37_2.png" border="0"
 width="320" alt="" /></a><br>

接続が正常に出来なかった場合には、デバイスプラグインが正常にDevice Connect Managerに登録されていない場合もあります。
その場合には、Device Connect Managerを再起動してください。

右上のSETTINGSボタンを押下することで設定画面に遷移することできます。

<a href="DevicePluginManual/image38.png" target="_blank">
<img src="DevicePluginManual/image38.png" border="0"
 width="320" alt="" /></a>

ここで、Device Connect ManagerのOn/Offスイッチで、再起動することができます。

<a href="DevicePluginManual/image39.png" target="_blank">
<img src="DevicePluginManual/image39.png" border="0"
 width="320" alt="" /></a>

再起動ができたら、前の画面に戻り再度虫眼鏡ボタンを押下して正しいレスポンスが返ってくるかを確認してください。
それでも表示されない場合には、デバイスプラグインの実装に問題があるので、プログラムを確認してください。

### <a name="section4_3">4.3 Profileの実行
ここまで出来たのならば、次に実装しておいたServiceInformationProfileを実行してみます。
まず、ServiceInformationProfileの実行の前にデバイスの検索を行うと、ServiceIdの指定をすることができるようになります。
ServiceIdの選択は以下の順で赤枠を選択していってください。

<a href="DevicePluginManual/image40.png" target="_blank">
<img src="DevicePluginManual/image40.png" border="0"
 width="320" alt="" /></a>


HTTP MethodはGETなのでそのままにしてください。次に、Profileを以下の順番で選択します。

<a href="DevicePluginManual/image41.png" target="_blank">
<img src="DevicePluginManual/image41.png" border="0"
 width="320" alt="" /></a>


他のProfileでは、Interfaceがなく、Attributeを指定するProfileがほとんどです。その場合はInterfaceを指定しなくても構いません。

ここまでを選択すると以下のようになります。この状態でSendを選択すると以下のようなRESTfulなリクエストが送信される事になります。<br>
http://localhost:4035/gotapi/serviceinformation?serviceId=.....<br>
<br>
DeviceConnectAPIのURLの構造は以下のようになっています。<br>
http://localhost:4035/gotapi/{Profile名}/{Interface名}/{Attribute名}?パラメータ<br>
もしくは、<br>
http://localhost:4035/gotapi/{Profile名}/{Attribute名}?パラメータ<br>
<br>
まずは、UIアプリの認証を行うために、設定から、「Request Access Token」を押してください。<br>

<a href="DevicePluginManual/image43_1.png" target="_blank">
<img src="DevicePluginManual/image43_1.png" border="0"
 width="320" alt="" /></a><br>

 認証画面が表示されますので、同意するを押してください。<br>
 これによって、UIアプリ側の認証が完了し、リクエストが投げられる状態になります。<br>
 この状態でSendボタンを押してください。<br>

<a href="DevicePluginManual/image43_2.png" target="_blank">
<img src="DevicePluginManual/image43_2.png" border="0"
 width="320" alt="" /></a><br>

 今度は、デバイスプラグインの安全性を確認する認証画面がでますので、同意するを押してください。それによって、/serviceinformationが実行されます。<br>


<a href="DevicePluginManual/image44_1.png" target="_blank">
<img src="DevicePluginManual/image44_1.png" border="0"
 width="320" alt="" /></a><br>

ここまで実装する事によって、デバイスプラグインがサポートしているProfileの一覧が以下のように表示されます。<br>

<a href="DevicePluginManual/image44_2.png" target="_blank">
<img src="DevicePluginManual/image44_2.png" border="0"
 width="320" alt="" /></a>

### <a name="section4_3">4.3 設定画面の起動
デバイスプラグインの設定画面を起動するには、/systemで取得できるid(pluginId)を/system/device/wakeup?pluginId=~により開くことができる。<br>

<a href="DevicePluginManual/image79.png" target="_blank">
<img src="DevicePluginManual/image79.png" border="0"
 width="320" alt="" /></a><br>

pluginIdというパラメータで/systemで取得したidを設定する。<br>
  <a href="DevicePluginManual/image80.png" target="_blank">
<img src="DevicePluginManual/image80.png" border="0"
 width="320" alt="" /></a><br>

 以下のような画面が起動する。<br>
 <a href="DevicePluginManual/image81.png" target="_blank">
<img src="DevicePluginManual/image81.png" border="0"
 width="320" alt="" /></a><br>

## <a name="section5">5. APPENDIX
### <a name="section5_1">5.1 非同期の処理について
デバイスによっては、処理に時間のかかる命令が存在します。その場合は次のコーディングポリシーに従う：例えばプロファイルで実装するonGetReceive()でそういった命令を処理する場合には、別のスレッドで処理を行わせ最終的にレスポンスを返させる様にし、onGetReceive()ではfalseを返却して早々に処理を終えてください。

例えば、デバイスの検索に時間がかかる場合には、以下のサンプルのように別スレッドとして検索を行うこともできます。
処理が完了した後に、明示的にsendBroadcastを行い、レスポンスを返却する必要があります。

ただし、Device Connect Managerも永遠にはレスポンスを待つことはしません。
タイムアウトが存在し、その時間内に返却がない場合には、リクエストはエラーとして処理されてしまいます。

現実装では、30秒でタイムアウトするので、この時間内にレスポンスを返却しなければなりません。

ExampleServiceDiscoveryProfile.java

```java
/** サンプルのサービスID. */
private static final String SERVICE_ID = "example_service_id";

/** サンプルのデバイス名. */
private static final String DEVICE_NAME = "Example Device";

/**
 * Service Discoveryプロファイル.
 * [/servicediscovery]に対応するメソッド.
 * @param request リクエスト
 * @param response レスポンス
 * @return 即座に返却する場合はtrue, 非同期に返却する場合はfalse
 */
 @Override
 public boolean onGetServices(final Intent request, final Intent response) {

   new Thread(new Runnable() {
     @Override
     public void run() {
       List<Bundle> services = new ArrayList<Bundle>();
       Bundle service = new Bundle();
       setId(service, SERVICE_ID);
       setName(service, DEVICE_NAME);
       setType(service, NetworkType.WIFI);
       setOnline(service, true);
       services.add(service);
       setServices(response, services.toArray(new Bundle[services.size()]));
       setResult(response, IntentDConnectMessage.RESULT_OK);
       getContext().sendBroadcast(response);
     }
   }).start();
   return false;
}
```


### <a name="section5_2">5.2 イベント処理について</a>
デバイスからアプリに対してイベントを通知したい場合に、イベント処理を実装することで送信することができます。

代表的なイベントとしては、加速度センサーなどがあります。

<a href="DevicePluginManual/image82.png" target="_blank">
<img src="DevicePluginManual/image82.png" border="0"
 width="481" alt="" /></a>

イベントの管理には、EventManagerというユーティリティークラスを利用して実装します。

#### <a name="section5_2_1">5.2.1 イベントの登録</a>
PUTコマンドで送られてきた時にイベントを登録します。<br>
イベント登録用のonPutXXXX()のメソッドを実装し、EventManager#addEventでイベントを登録することができます。

イベント用のメソッドについては、<a href="https://github.com/DeviceConnect/DeviceConnect-Android/wiki/3.Device-Connect-Android-Intent-API-Specification"> Device Connect Android Intent API Specification</a>から各プロファイル仕様を確認してください。<br>

#### <a name="section5_2_2">5.2.2 イベントの送信</a>
登録されているイベントが発生した時には、DConnectMessageService#sendEventを用いてイベントを送信します。

EventManager#getEventListを用いて、登録されているイベントの一覧を取得し、それぞれの宛先にイベントを送信します。

#### <a name="section5_2_3">5.2.3 イベントの解除</a>
登録されているイベントは、 DELETEコマンドが送られてきた時に解除します。<br>
イベント停止用のonDeleteXXXX()のメソッドを実装し、EventManager#removeEventでイベントを解除することができます。<br>

また、すべてのイベントを解除する<a href="https://github.com/DeviceConnect/DeviceConnect-Android/wiki/3.27.System#system_events_unregister">System Events Unregister API</a>があります。<br>
このAPIが呼び出された場合には、登録されているイベントをすべて解除する必要があります。

#### <a name="section5_2_4">5.2.4 イベントのサンプルコード</a>
以下のサンプルでは定期的に加速度センサーのイベントを通知します。

ExampleDeviceOrientationProfile.java

```java
public class ExampleDeviceOrientationProfile extends DeviceOrientationProfile {
    private ScheduledExecutorService mExecutor = Executors.newSingleThreadScheduledExecutor();

    public ExampleDeviceOrientationProfile() {
        // 2秒毎にイベントを発生させるためのスケジュールを登録
        mExecutor.scheduleAtFixedRate(new Runnable() {
            publci void run() {
                notifyDeviceOrientation("example_service_id");
            }
        }, 2, 2, TimeUnit.SECONDS);
    }

    @Override
    protected boolean onPutOnDeviceOrientation(Intent request, Intent response, String serviceId,
            String sessionKey) {
        EventError error = EventManager.INSTANCE.addEvent(request);
        if (error == EventError.NONE) {
            setResult(response, DConnectMessage.RESULT_OK);
        } else {
            MessageUtils.setUnknownError(response);
        }
        return true;
    }

    @Override
    protected boolean onDeleteOnDeviceOrientation(Intent request, Intent response, String serviceId,
            String sessionKey) {
        EventError error = EventManager.INSTANCE.removeEvent(request);
        if (error == EventError.NONE) {
            setResult(response, DConnectMessage.RESULT_OK);
        } else if (error == EventError.INVALID_PARAMETER) {
            MessageUtils.setInvalidRequestParameterError(response);
        } else if (error == EventError.FAILED) {
            MessageUtils.setUnknownError(response, "Failed to delete event.");
        } else if (error == EventError.NOT_FOUND) {
            MessageUtils.setUnknownError(response, "Not found event.");
        } else {
            MessageUtils.setUnknownError(response);
        }
        return true;
    }

    /**
     * サンプル用にメッセージを送信する。
     * @param serviceId イベントを発生するサービスID
     */
    private void notifyDeviceOrientation(String serviceId) {
        ExampleDeviceService service = (ExampleDeviceService) getContext();
        List<Event> events = EventManager.INSTANCE.getEventList(serviceId,
           getProfileName(), null, ATTRIBUTE_ON_DEVICE_ORIENTATION);
        synchronized (events) {
            for (Event event : events) {
                Intent intent = EventManager.createEventMessage(event);
                setOrientation(intent);
                service.sendEvent(intent, event.getAccessToken());
            }
        }
    }

    /**
     * メッセージにサンプルデータを設定する.
     * @param message メッセージ
     */
    private void setOrientation(final Intent message) {
        Bundle orientation = new Bundle();
        Bundle a1 = new Bundle();
        setX(a1, 0.0);
        setY(a1, 0.0);
        setZ(a1, 0.0);
        setAcceleration(orientation, a1);

        Bundle a2 = new Bundle();
        setX(a2, 0.0);
        setY(a2, 0.0);
        setZ(a2, 0.0);
        setAccelerationIncludingGravity(orientation, a2);

        Bundle r = new Bundle();
        setAlpha(r, 0.0);
        setBeta(r, 0.0);
        setGamma(r, 0.0);
        setRotationRate(orientation, r);

        setOrientation(message, orientation);
        setInterval(orientation, 0);
    }
}
```
