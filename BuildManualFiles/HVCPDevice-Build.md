## 目次
* [1. Android HVC-PプラグインのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのビルド手順](#section2)
     * [2.1. usb-serial-for-androidのImport](#section2.1)
     * [2.2. dConnectDeviceHVCPのImport](#section2.2)
     * [2.3. dConnectDeviceHVCPのBuild](#section2.3)


## <a name="section1"> 1. Android HVC-PプラグインのBuildに必要なパッケージ</a>
Android HVCプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|
|usb-serial-for-android|AndroidでUSBシリアル通信をサポートするライブラリ。|

**OMRON 社より HVC-P の販売が2018年3月をもって終了しているため、新規に購入することができませんのでご注意ください。**<br>
[HVC-Pサポート情報](https://plus-sensing.omron.co.jp/product/hvc-p.html)

## <a name="section2"> 2. プロジェクトのBuild手順</a>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1 usb-serial-for-androidのImport

dConnectDeviceHVCPデバイスプラグインをビルドするためには、mik3y様の[usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android)というライブラリを以下のように配置する必要があります。
usb-serial-for-androidのGitHubのZIPダウンロードし、解凍したフォルダをそのままdConnectDeviceHVCPに配置してください。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHVCP/usb-serial-for-android-master
```


### <a name="section2.2">2.2 dConnectDeviceHVCPのImport

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceHVCPを選択してください。<br>
dConnectDeviceHVCPは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHVCPにあります。

<center>
<a href="BuildManualFiles/HVCPAndroid/HVCPImage01.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/HVCPImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.3">2.3 dConnectDeviceHVCPのBuild</a>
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

