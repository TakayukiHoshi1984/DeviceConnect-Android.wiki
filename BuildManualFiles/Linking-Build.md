## 目次
* [1. Android LinkingプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部 SDK](#section1.2)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. 外部SDKの設定](#section2.1)
      * [2.1.1. Linking SDK](#section2.1.1)
   * [2.2. Android Studio](#section2.2)
     * [2.2.1. dConnectDeviceLinkingのImport](#section2.2.1)
     * [2.2.2. dConnectDeviceLinkingのBuild](#section2.2.2)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1"> 1. Android LinkingプラグインのBuildに必要なパッケージ</a><br>
Android LinkingプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 外部 SDK</a><br>

|項目|説明|
|:--|:--|
|LinkingSDK|Linking用のSDK。LinkingアプリとのIntent処理などをラップ。|

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではAndroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1. 外部SDKの設定</a>
#### <a name="section2.1.1">2.1.1. Linking SDK</a>
下記のページにて、所定の手順に従い、Android用のSDK ver 2.0.0をダウンロードしてください。

<a href="https://linkingiot.com/developer/">https://linkingiot.com/developer/</a>

ダウンロード後、PC上の任意の場所に解凍してください。以下、解凍したフォルダのパスを{Linking SDK}とします。

現在の最新版 (v2.0.0) では、下記のフォルダにSDKのJARファイルが配置されています。

```
{Linking SDK}/sdaiflib.jar
```

下記のlibsフォルダを作成し、そこに上記のJARファイルをコピーしてください。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceLinking/app/libs
```

以上により、外部SDKへの依存関係が解決されます。

### <a name="section2.2">2.2. Android Studio</a>
#### <a name="section2.2.1">2.2.1. dConnectDeviceLinkingのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="BuildManualFiles/LinkingAndroid/LinkingImage001.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage001.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceLinkingを選択してください。<br>
dConnectDeviceLinkingは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceLinkingにあります。<br>
<br>
<a href="BuildManualFiles/LinkingAndroid/LinkingImage002.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage002.png" border="0"
 width="443" alt="" /></a>

 dConnectDeviceLinkingを選択すると、このようなウィンドウが表示されます。<br>
 赤く囲まれたところを押してください。<br>

 <a href="BuildManualFiles/LinkingAndroid/LinkingImage003.png" target="_blank">
 <img src="BuildManualFiles/LinkingAndroid/LinkingImage003.png" border="0"
  width="304" alt="" /></a>

#### <a name="section2.2.2">2.2.2. dConnectDeviceLinkingのBuild</a>

 Importが終わったら、このようなウィンドウが表示されます。<br>
 赤く囲まれたところを押してください。<br>

<a href="BuildManualFiles/LinkingAndroid/LinkingImage004.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage004.png" border="0"
 width="400" alt="" /></a>

 [Edit Configurations...]を選択してください。<br>

 <a href="BuildManualFiles/LinkingAndroid/LinkingImage005.png" target="_blank">
 <img src="BuildManualFiles/LinkingAndroid/LinkingImage005.png" border="0"
  width="400" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="BuildManualFiles/LinkingAndroid/LinkingImage006.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage006.png" border="0"
 width="435" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="BuildManualFiles/LinkingAndroid/LinkingImage007.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage007.png" border="0"
 width="400" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="BuildManualFiles/LinkingAndroid/LinkingImage008.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage008.png" border="0"
 width="316" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>
