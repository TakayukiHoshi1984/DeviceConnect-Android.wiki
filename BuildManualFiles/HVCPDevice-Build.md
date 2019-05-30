## 目次
* [1. Android HVCプラグインのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのビルド手順](#section2)
     * [2.1. usb-serial-for-androidのImport](#section2.1)
     * [2.2. dConnectDeviceHVCのImport](#section2.2)
     * [2.3. dConnectDeviceHVCのBuild](#section2.3)

#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>

#### ※注意2：<br>Windowsでは展開するディレクトリ位置によっては、ファイルパスが長すぎるためにエラーとなりますので、その場合はDeviceConnect-Androidをルートフォルダ(C:¥直下など）に展開してください。<br>
本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。


## <a name="section1"> 1. Android HVCプラグインのBuildに必要なパッケージ</a>
Android HVCプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|
|usb-serial-for-android|AndroidでUSBシリアル通信をサポートするライブラリ。|

## <a name="section2"> 2. プロジェクトのBuild手順</a>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br

### <a name="section2.1">2.1 usb-serial-for-androidのImport

dConnectDeviceHVCPデバイスプラグインをビルドするためには、mik3y様の[usb-serial-for-android](https://github.com/mik3y/usb-serial-for-android)というライブラリを以下のように配置する必要があります。
usb-serial-for-androidのGitHubのZIPダウンロードし、解凍したフォルダをそのままdConnectDeviceHVCPに配置してください。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHVCP/usb-serial-for-android-master
```



### <a name="section2.2">2.2 dConnectDeviceHVCのImport

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/HVCPAndroid/screenshot001.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot001.png" border="0" width="364" alt="" />
</a>

dConnectDeviceHVCを選択してください。<br>
dConnectDeviceHVCは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHVCにあります。

<a href="BuildManualFiles/HVCPAndroid/screenshot002.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot002.png" border="0" width="443" alt="" />
</a>

### <a name="section2.3">2.3 dConnectDeviceHVCのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/HVCPAndroid/screenshot003.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot003.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/HVCPAndroid/screenshot004a.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot004a.png" border="0" width="400" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/HVCPAndroid/screenshot005.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot005.png" border="0" width="400" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/HVCPAndroid/screenshot004b.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot004b.png" border="0" width="400" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceHVCを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="BuildManualFiles/HVCPAndroid/screenshot006.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot006.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/HVCPAndroid/screenshot004c.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot004c.png" border="0" width="400" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/HVCPAndroid/screenshot007.png" target="_blank">
<img src="BuildManualFiles/HVCPAndroid/screenshot007.png" border="0" width="316" alt="" />
</a>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

#### ※注意：このデバイスプラグインでは、Bluetooth Low Energyを使用しているために、AndroidOS 4.3以前のデバイスでは動作しません。
