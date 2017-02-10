## 目次

* [1. dConnectDeviceSonySWのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
   * [2.1. dConnectDeviceSonySWのImport](#section2.1)
   * [2.2. dConnectDeviceSonySWのBuild](#section2.2)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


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

<a href="BuildManualFiles/SonySWAndroid/SWImage1.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage1.png" border="0" width="360" alt="" />
</a>

dConnectDeviceSonySWを選択してください。
dConnectDeviceSonySWは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSonySWにあります。

<a href="BuildManualFiles/SonySWAndroid/SWImage2.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage2.png" border="0" width="300" alt="" />
</a>

### <a name="section2.2"> 2.2 dConnectDeviceSonySWのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/SonySWAndroid/SWImage3.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage3.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/SonySWAndroid/SWImage4.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage4.png" border="0" width="304" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/SonySWAndroid/SWImage5.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/SonySWAndroid/SWImage6.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage6.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/SonySWAndroid/SWImage7.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage7.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/SonySWAndroid/SWImage8.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage8.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/SonySWAndroid/SWImage9.png" target="_blank">
<img src="BuildManualFiles/SonySWAndroid/SWImage9.png" border="0" width="316" alt="" />
</a>
