
## 目次
* [1. dConnectDeviceHitoeのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
   * [2.1. Hitoeのライブラリの配置](#section2.1)
   * [2.2. dConnectDeviceHitoeのImport](#section2.2)
   * [2.3. dConnectDeviceHitoeのBuild](#section2.3)

#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>

#### ※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1">1. dConnectDeviceHitoeのBuildに必要なパッケージ</a>

dConnectDeviceHitoeプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのImport手順</a>
### <a name="section2.1">2.1 Hitoeのライブラリの配置</a>
Hitoeのサンプルアプリは、以下のサイトで公開されています。

[docomo Developer support](https://dev.smt.docomo.ne.jp/?p=docs.api.page&api_name=iot_control&p_name=sdk#tag01)

ライブラリの中の/HitoeTransmitter_SDK_for_Android_vx.y.z/sample/Sample/app/libs
にある以下のjarファイルを利用します。
* achartengine-1.1.0.jar
* docomo-hitoetransmitter-android-sdk-1.1.0.jar
* docomo-hitoetransmittereai-android-sdk-1.1.0.jar

下記のディレクトリに配置してください。

```
/DeviceConnect-Android/dConnectDevicePlugin/dConnectDeviceHitoe/app/libs
```

<img src="BuildManualFiles/HitoeAndroid/HitoeImage10.png" border="0" width="699" alt="" />


* SOファイル
	* /armeabi/libHitoeSDK.so
	* /armeabi/libHitoeSdkEAI.so
	* /armeabi-v7a/libHitoeSDK.so
	* /armeabi-v7a/libHitoeSdkEAI.so

/armeabiと/armeabi-v7aのディレクトリを、下記のディレクトリ以下に配置してください。

```
/DeviceConnect-Android/dConnectDevicePlugin/dConnectDeviceHitoe/app/src/main/jniLibs
```

<img src="BuildManualFiles/HitoeAndroid/HitoeImage11.png" border="0" width="699" alt="" />

### <a name="section2.2">2.2 dConnectDeviceHitoe のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage1.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceHitoeを選択してください。<br>
dConnectDeviceHitoeは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHitoeにあります。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage2.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage2.png" border="0" width="480" alt="" />
</a>

### <a name="section2.3">2.3 dConnectDeviceHitoe のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>

<a href="BuildManualFiles/HitoeAndroid/HitoeImage3.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage3.png" border="0" width="699" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage4.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage4.png" border="0" width="699" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage5.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage6.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage6.png" border="0" width="699" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceHitoeを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage7.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage7.png" border="0" width="435"alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage8.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage8.png" border="0" width="699" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/HitoeAndroid/HitoeImage9.png" target="_blank">
<img src="BuildManualFiles/HitoeAndroid/HitoeImage9.png" border="0" width="316" alt="" />
</a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

