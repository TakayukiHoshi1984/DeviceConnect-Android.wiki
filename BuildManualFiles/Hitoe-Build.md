
## 目次
* [1. dConnectDeviceHitoeのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
   * [2.1. Hitoeのライブラリの配置](#section2.1)
   * [2.2. dConnectDeviceHitoeのImport](#section2.2)
   * [2.3. dConnectDeviceHitoeのBuild](#section2.3)

## <a name="section1">1. dConnectDeviceHitoeのBuildに必要なパッケージ</a>

dConnectDeviceHitoeプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのImport手順</a>
### <a name="section2.1">2.1 Hitoeのライブラリの配置</a>
Hitoeのサンプルアプリは、以下のサイトで公開されています。

[docomo Developer support](https://dev.smt.docomo.ne.jp/?p=docs.api.page&api_name=iot_control&p_name=sdk#tag01)<br>
**2019年4月26日でHitoeSDKの公開は停止している。**

ライブラリの中の/HitoeTransmitter_SDK_for_Android_vx.y.z/sample/Sample/app/libs
にある以下のjarファイルを利用します。
* achartengine-1.1.0.jar
* docomo-hitoetransmitter-android-sdk-1.1.0.jar
* docomo-hitoetransmittereai-android-sdk-1.1.0.jar

下記のディレクトリに配置してください。

```
/DeviceConnect-Android/dConnectDevicePlugin/dConnectDeviceHitoe/app/libs
```

<center>
<a href="BuildManualFiles/HitoeAndroid/HitoeImage02.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage02.png" border="0" width="699" alt="" />
</a>
</center>

* SOファイル
	* /armeabi/libHitoeSDK.so
	* /armeabi/libHitoeSdkEAI.so
	* /armeabi-v7a/libHitoeSDK.so
	* /armeabi-v7a/libHitoeSdkEAI.so

/armeabiと/armeabi-v7aのディレクトリを、下記のディレクトリ以下に配置してください。

```
/DeviceConnect-Android/dConnectDevicePlugin/dConnectDeviceHitoe/app/src/main/jniLibs
```

<center>
<a href="BuildManualFiles/HitoeAndroid/HitoeImage03.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage03.png" border="0" width="699" alt="" />
</a>
</center>

### <a name="section2.2">2.2 dConnectDeviceHitoe のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceHitoeを選択してください。<br>
dConnectDeviceHitoeは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHitoeにあります。

<center>
    <a href="BuildManualFiles/HitoeAndroid/HitoeImage01.png" target="_blank">
        <img src="BuildManualFiles/HitoeAndroid/HitoeImage01.png" border="0" width="364" alt="" />
    </a>
</center>

### <a name="section2.3">2.3 dConnectDeviceHitoe のBuild</a>

以下のボタンを押してください。Gradleビルドが始まります。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage02.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage02.png" border="0" width="66" alt="" />
    </a>
</center>
<br>

次に、[Edit Configurations...]を押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage06.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage06.png" border="0" width="144" alt="" />
    </a>
</center>

新しくウィンドウが出てきます。まず左側のAndroid App内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage07.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage07.png" border="0" width="364" alt="" />
    </a>
</center>

次に、Runボタンを押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage03.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage03.png" border="0" width="50" alt="" />
    </a>
</center>


その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage09.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage09.png" border="0" width="316" alt="" />
    </a>
</center>

**※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。**<br>
<br><br>
**※注意：このデバイスプラグインでは、Bluetooth Low Energyを使用しているために、AndroidOS 4.3以前のデバイスでは動作しません。**
