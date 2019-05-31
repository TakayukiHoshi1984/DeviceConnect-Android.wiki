
## 目次
* [1. dConnectDeviceUVCのBuildに必要なパッケージ](#section1)
     * [1.1. Device Connect SDK](#section1.1)
     * [1.2. 外部ライブラリ](#section1.2)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. Android NDKの設定](#section2.1)
     * [2.2. dConnectDeviceUVCのImport](#section2.2)
     * [2.3. dConnectDeviceUVCのBuild](#section2.3)


## <a name="section1"> 1. Android UVCプラグインのBuildに必要なパッケージ</a>
Android UVCプラグインのBuildに必要なパッケージは以下の通りになります。なお、本プラグインのプロジェクト設定では以下のパッケージは自動的にインポートされるため、手動でインポートする必要はありません。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 依存するライブラリ</a><br>

|項目|説明|
|:--|:--|
|<a href="https://github.com/saki4510t/UVCCamera">UVCCamera</a>|UVCデバイスとの通信用ライブラリ。（USBカメラの映像をJava側へ通知するように改修済み）|

## <a name="section2">2. プロジェクトのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。

以下、Android Studio 1.5.1でのビルド手順です。それ以外のバージョンでは手順が変わる可能性がありますので、ご注意ください。

### <a name="section2.1">2.1. Android NDKの設定</a>

Android Studioを起動し、下記のメニューを開いてください。

File> Project Structure... > SDK Location > Android NDK Location

UVCデバイスプラグインは、NDKr17以前でのみビルドすることができます。
過去のNDKについては[こちら](https://developer.android.com/ndk/downloads/older_releases.html?hl=ja)からダウンロードしてください。
Android NDK Locationが未設定の場合は、「Edit」をクリックしてください。以降、Android Studio上の案内に従って、Android NDK Locationを設定してください。

<a href="BuildManualFiles/Common/AndroidStudioImage13.png" target="_blank">
<img src="BuildManualFiles/Common/AndroidStudioImage13.png" border="0" width="364" alt="" />
</a>

設定済みの場合は、次節の手順へスキップしてください。

### <a name="section2.2">2.2. dConnectDeviceUVC のImport</a>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceUVCを選択してください。
dConnectDeviceUVCは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceUVCにあります。<br>

<center>
<a href="BuildManualFiles/UVCAndroid/UVCImage01.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.4">2.4. dConnectDeviceUVC のBuild</a>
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

