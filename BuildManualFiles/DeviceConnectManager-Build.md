## 目次
* [1. dConnectManagerのBuildに必要なパッケージ](#section1)
* [2. dConnectManagerのBuild手順](#section2)
    * [2.1. dConnectManagerのImport](#section2.1)
    * [2.2. dConnectManagerのBuild](#section2.2)

#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="350" alt="" />
    </a>
</center>

#### ※注意2：<br>Windowsでは展開するディレクトリ位置によっては、ファイルパスが長すぎるためにエラーとなりますので、その場合はDeviceConnect-Androidをルートフォルダ(C:¥直下など）に展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。

## <a name="section1"> 1. dConnectManagerのBuildに必要なパッケージ</a>

dConnectManagerのBuildに必要なパッケージは、以下の通りです。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectSDKAndroid|Androidに関する部分のSDK。|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。<br>上記のdConnectSDKAndroidをAndroidライブラリとして参照。|
|dConnectServer|Device Connectサーバのインタフェース。|
|dConnectServerNanoHttpd|Device Connectサーバの実装。|
|dConnectLibStreaming|Device Connectのライブストリーミング用ライブラリ。|
|dConnectDemoLib|Device Connectのサンプルアプリ用のライブラリ。|
|dConnectDeviceHost|Hostプラグイン。Managerに同梱されるために必要となる。|

## <a name="section2">2. dConnectManagerのBuild手順</a>

{レポジトリフォルダ}は、GitHubからプロジェクトをチェックアウトしたフォルダを指します。
本書では、androidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。

### <a name="section2.1"> 2.1 dConnectManagerのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/ManagerImage1.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/ManagerImage1.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectManagerを選択してください。<br>
dConnectManagerは<br>
{レポジトリフォルダ}/dConnectManager/dConnectManagerにあります。<br>

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/dConnectManager.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/dConnectManager.png" border="0" width="443" alt="" />
    </a>
</center>

### <a name="section2.2"> 2.2 dConnectManagerのBuild</a>
Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/ManagerImage3.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/ManagerImage3.png" border="0" width="304" alt="" />
    </a>
</center>

下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/ManagerImage4.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/ManagerImage4.png" border="0" width="304" alt="" />
    </a>
</center>

このような画面が出ますが、OKを押します。

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/ManagerImage5.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/ManagerImage5.png" border="0" width="380" alt="" />
    </a>
</center>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/ManagerImage8.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/ManagerImage8.png" border="0" width="304" alt="" />
    </a>
</center>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<center>
    <a href="BuildManualFiles/img_DeviceConnectManager/ManagerImage9.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/ManagerImage9.png" border="0" width="316" alt="" />
    </a>
</center>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>
