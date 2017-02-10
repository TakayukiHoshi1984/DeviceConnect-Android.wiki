## 目次
* [1. Android Slack Bot デバイスプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. Android Studio](#section2.1)
     * [2.1.1. dConnectDeviceSlackMessageHookのImport](#section2.1.1)
     * [2.1.2. dConnectDeviceSlackMessageHookのBuild](#section2.1.2)


####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1"> 1. Android Slack BotデバイスプラグインのBuildに必要なパッケージ</a><br>
SlackBotバイスプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではAndroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1. Android Studio</a>
#### <a name="section2.1.1">2.1.1. dConnectDeviceSlackMessageHookのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="AWSIoTAndroid/AWSIoTImage001.png" target="_blank">
<img src="AWSIoTAndroid/AWSIoTImage001.png" border="0"
 width="400" height="240" alt="" /></a>

dConnectDeviceSlackMessageHookを選択してください。<br>
dConnectDeviceSlackMessageHookは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSlackMessageHookにあります。<br>
<br>
<a href="BuildManualFiles/SlackBotAndroid/SlackBot001.png" target="_blank">
<img src="BuildManualFiles/SlackBotAndroid/SlackBot001.png" border="0"
 width="443" alt="" /></a>

 dConnectDeviceSlackMessageHookを選択すると、このようなウィンドウが表示されます。<br>
 赤く囲まれたところを押してください。<br>

 <a href="AWSIoTAndroid/AWSIoTImage003.png" target="_blank">
 <img src="AWSIoTAndroid/AWSIoTImage003.png" border="0"
  width="304" alt="" /></a>

#### <a name="section2.1.3">2.1.3. ConnectDeviceSlackMessageHookのBuild</a>

slack-pluginを選択します。

<a href="BuildManualFiles/SlackBotAndroid/SlackBot002.png" target="_blank">
<img src="BuildManualFiles/SlackBotAndroid/SlackBot002.png" border="0"
 width="400" alt="" /></a>

赤く囲まれているRunボタンを押してください。<br>

<a href="WebRTCAndroid/WebRTCImage010.png" target="_blank">
<img src="WebRTCAndroid/WebRTCImage010.png" border="0"
 width="400" alt="" /></a>

その後、このような画面が出てくるので、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="AWSIoTAndroid/AWSIoTImage011.png" target="_blank">
<img src="AWSIoTAndroid/AWSIoTImage011.png" border="0"
 width="316" alt="" /></a>


####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

