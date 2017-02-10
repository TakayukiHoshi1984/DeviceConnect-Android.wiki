## 目次
* [1. Android ThetaプラグインのBuildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. 外部SDKの設定](#section2.1)
     * [2.1.1. RICOH THETA SDK](#section2.1.1)
   * [2.2. Android Studio](#section2.2)
     * [2.2.1. dConnectDeviceThetaのImport](#section2.2.1)
     * [2.2.2. dConnectDeviceThetaのBuild](#section2.2.2)


####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1"> 1. Android ThetaプラグインのBuildに必要なパッケージ</a>

Android ThetaプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 外部SDK</a>
|項目|説明|
|:--|:--|
|RICOH THETA SDK for Android|Android端末からRICOH THETAにアクセスするためのAPIを提供するSDK。|

## <a name="section2"> 2. プロジェクトのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。

### <a name="section2.1">2.1. 外部SDKの設定</a>

#### <a name="section2.1.1">2.1.1. RICOH THETA SDK</a>
下記のページにて、所定の手順に従い、Android用のSDK ver 0.3.1をダウンロードしてください。

<a href="https://developers.theta360.com/ja/docs/sdk/download.html">https://developers.theta360.com/ja/docs/sdk/download.html</a>

ダウンロード後、PC上の任意の場所に解凍してください。以下、解凍したフォルダのパスを{THETA SDK}とします。

現在の最新版 (v0.3.1) では、下記のフォルダにSDKのJARファイルが配置されています。

```
{THETA SDK}/lib/bin/ricoh-theta4j.0.3.1.jar
```

下記のlibsフォルダを作成し、そこに上記のJARファイルをコピーしてください。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceTheta/app/libs
```

以上により、外部SDKへの依存関係が解決されます。

### <a name="section2.2">2.2. Android Studio</a>
#### <a name="section2.2.1">2.2.1. dConnectDeviceThetaのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot001.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot001.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceThetaを選択してください。<br>
dConnectDeviceThetaは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceThetaにあります。<br>
<br>
<a href="BuildManualFiles/ThetaAndroid/screenshot002.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot002.png" border="0"
 width="443" alt="" /></a>

#### <a name="section2.2.2">2.2.2. dConnectDeviceThetaのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot003.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot003.png" border="0"
 width="304" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot004a.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot004a.png" border="0"
 width="400" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot005.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot005.png" border="0"
 width="400" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot004b.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot004b.png" border="0"
 width="400" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceThetaを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot006.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot006.png" border="0"
 width="435" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot004c.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot004c.png" border="0"
 width="400" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="BuildManualFiles/ThetaAndroid/screenshot007.png" target="_blank">
<img src="BuildManualFiles/ThetaAndroid/screenshot007.png" border="0"
 width="316" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>