
## 目次
* [1. AndroidのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. dConnectDeviceHue のImport](#section2.1)
     * [2.2. dConnectDeviceHue のBuild](#section2.2)
     * [2.3. dConnectDeviceHue のBuild(Android Things)](#section2.3)

## <a name="section1"> 1. dConnectDeviceHueのBuildに必要なパッケージ</a>

dConnectDeviceHueのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. dConnectDeviceHueのBuild手順</a>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。

### <a name="section2.1">2.1 Hue のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceHueを選択してください。<br>
dConnectDeviceHueは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHueにあります。

<center>
<a href="BuildManualFiles/HueAndroid/HueImage01.png" target="_blank">
<img src="BuildManualFiles/HueAndroid/HueImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.2">2.2 dConnectDeviceHue のBuild</a>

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

### <a name="section2.3">2.3 dConnectDeviceHue のBuild(Android Things)</a>

Android Things版のビルドを行う場合は、まずAndroidStudioの左下の図の場所を押してBuild Variantsを表示する。<br>
<br>
<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage18.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage18.png" border="0" width="316" alt="" />
    </a>
</center>

Build Variantsを押してthingsDebugあるいはthingsReleaseを選択する。<br>
<br>
<center>
    <a href="BuildManualFiles/HueAndroid/HueImage03.png" target="_blank">
        <img src="BuildManualFiles/HueAndroid/HueImage03.png" border="0" width="316" alt="" />
    </a>
</center>
<br>
Build VariantsがthingsDebugあるいはthingsReleaseの状態でRunボタンを押すことでThings向けのDevice Plug-inをインストールすることができる。
<br>
<center>
    <a href="BuildManualFiles/HueAndroid/HueImage04.png" target="_blank">
        <img src="BuildManualFiles/HueAndroid/HueImage04.png" border="0" width="316" alt="" />
    </a>
</center>
