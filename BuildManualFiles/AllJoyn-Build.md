## 目次
* [1. Android AllJoynプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. プロジェクトのビルド手順](#section2)
     * [2.1. dConnectDeviceAllJoynのImport](#section2.1)
     * [2.2. dConnectDeviceAllJoynのBuild](#section2.2)

## <a name="section1"> 1. Android AllJoynプラグインのBuildに必要なパッケージ</a>
Android AllJoynプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 外部SDK</a>
|項目|説明|
|:--|:--|
|AllJoyn Core SDK for Android|Android端末からAllJoyn機器にアクセスするためのAPIを提供するSDK。|

**現在、最新版のAllJoyn Core SDK for Androidには対応できていません。**<br>
**DeviceConnectのAllJoynプラグインは、v15.04を使用しています。**<br>
<br>
参考：[AllJoyn Core SDK for Android](https://github.com/alljoyn/core-alljoyn)

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1.1">2.1. dConnectDeviceAllJoynのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceAllJoynを選択してください。<br>
dConnectDeviceAllJoynは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceAllJoynにあります。

<center>
<a href="BuildManualFiles/AllJoynAndroid/AllJoynImage01.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/AllJoynImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.2">2.2. dConnectDeviceAllJoynのBuild</a>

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