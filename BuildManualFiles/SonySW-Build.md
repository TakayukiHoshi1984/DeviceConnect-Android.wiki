## 目次

* [1. dConnectDeviceSonySWのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
   * [2.1. dConnectDeviceSonySWのImport](#section2.1)
   * [2.2. dConnectDeviceSonySWのBuild](#section2.2)


## <a name="section1"> 1. dConnectDeviceSonySWのBuildに必要なパッケージ</a>

dConnectDeviceSonySWプラグインのBuildに必要なパッケージは以下の通りです。

|プロジェクト|説明|
|:--|:--|
|dConnectSDKAndroid|Androidに関連する部分のSDK|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。<br>上記のdConnectSDKAndroidをAndroidライブラリとして参照。|
|SmartExtentionAPI|Sony社製 Sony Add-on SDKに内包|
|SmartExtentionUtils|Sony社製 Sony Add-on SDKに内包|

## <a name="section2">2. プロジェクトのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。

### <a name="section2.1"> 2.1 dConnectDeviceSonySWのImport</a>
まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceSonySWを選択してください。
dConnectDeviceSonySWは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSonySWにあります。

<a href="BuildManualFiles/SonySWAndroid/SWImage2.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage2.png" border="0" width="300" alt="" />
</a>
<center>
<a href="BuildManualFiles/SonySWAndroid/SonySWImage01.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SonySWImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.2"> 2.2 dConnectDeviceSonySWのBuild</a>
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

最後に、Runボタンを押してください。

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

