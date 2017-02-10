## 目次
* [1. dConnectChromeCastのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. Application IDの取得方法](#section2.1)
     * [2.2. 必要なライブラリのインストール](#section2.2)
     * [2.3. dConnectDeviceChromeCast のImport](#section2.3)
     * [2.4. dConnectDeviceChromeCast のBuild](#section2.4)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


##<a name="section1">1. dConnectChromeCastのBuildに必要なパッケージ</a>

dConnectChromeCastのBuildに必要なパッケージは以下の通りになります。<br>

|プロジェクト|説明|
|:--|:--|
|android-support-v7-appcompat|Compatibility ActionBar|
|android-support-v7-mediarouter|Compatibility MediaRouter|
|google-play-services_lib|Google Play services client jar|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. dConnectDeviceChromeCastのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。


###<a name="section2.1">2.1. Application IDの取得方法</a>
ChromeCastを使用する場合は、Application IDを以下のサイトの手順により取得しなければいけません。
https://developers.google.com/cast/docs/registration

取得したApplication IDをChromeCastデバイスプラグインのプロジェクトのres/values/strings.xml
の中のapplication_idに書き換えてください。
```xml
   	<string name="application_id">[YOUR APPLICATION ID]</string>
```

Application IDが開発者用の場合は、ChromeCastに刻印されたIDをConsole画面に登録する必要があるので注意してください。

### <a name="section2.2">2.2 必要なライブラリのインストール</a>

Android SDK ManagerからExtrasのAndroid Support Libraryをインストールしてください。

<a href="BuildManualFiles/ChromeCastAndroid/image1.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/image1.png" border="0" width="364" alt="" />
</a>

Android SDK ManagerからExtrasのAGoogle Play servicesをインストールしてください。

<a href="BuildManualFiles/ChromeCastAndroid/image11.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/image11.png" border="0" width="364" alt="" />
</a>

### <a name="section2.3">2.3 dConnectDeviceChromeCastのImport</a>

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage1.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceChromeCastを選択してください。<br>
dConnectDeviceChromeCastは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceChromeCastにあります。<br>

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage2.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage2.png" border="0" width="443" alt="" />
</a>



### <a name="section2.4">2.4 dConnectDeviceChromeCastのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage3.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage3.png" border="0" width="608" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage4.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage4.png" border="0" width="608" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage5.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage6.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage6.png" border="0" width="608" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceChromeCastを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage7.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage7.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
app/res/values/strings.xmlの[YOUR APPLICATION ID]を[2.1.](#section2.1)で取得したApplication Idに書き換えてください。<br>
書き換えができたら、赤く囲まれているRunボタンを押してください。<br>

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage8.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage8.png" border="0" width="608" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage9.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage9.png" border="0" width="316" alt="" />
</a>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

