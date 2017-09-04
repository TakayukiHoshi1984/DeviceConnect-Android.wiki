## 目次
* [1. dConnectDeviceHOGPのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. dConnectDeviceHOGPのImport](#section2.1)
     * [2.2. dConnectDeviceHOGPのBuild](#section2.2)

**※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。**<br><br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br><br>
**※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。**<br><br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。

##<a name="section1"> 1. Android HOGPのBuildに必要なパッケージ</a>
dConnectDeviceHOGPのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1. dConnectDeviceHOGP のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/HOGPAndroid/HOGPImage1.png" target="_blank">
<img src="BuildManualFiles/HOGPAndroid/HOGPImage1.png" border="0" width="440" alt="" />
</a>

dConnectDeviceHOGPを選択してください。<br>
dConnectDeviceHOGPは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHOGPにあります。<br>

<a href="BuildManualFiles/HOGPAndroid/HOGPImage2.png" target="_blank">
<img src="BuildManualFiles/HOGPAndroid/HOGPImage2.png" border="0" width="440" alt="" />
</a>

### <a name="section2.2">2.2. dConnectDeviceHOGP のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>

<a href="BuildManualFiles/HOGPAndroid/HOGPImage3.png" target="_blank">
<img src="BuildManualFiles/HOGPAndroid/HOGPImage3.png" border="0" width="440" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/HOGPAndroid/HOGPImage4.png" target="_blank">
<img src="BuildManualFiles/HOGPAndroid/HOGPImage4.png" border="0" width="440" alt="" />
</a>

新しくウィンドウが出てきます。<br>
左側のAndroid App内のpluginを選択すると右側のような画面が出てきます。<br>
そこで、Launch Optionsの設定に[Nothing]を選択してOKを押してください。

<a href="BuildManualFiles/HOGPAndroid/HOGPImage5.png" target="_blank">
<img src="BuildManualFiles/HOGPAndroid/HOGPImage5.png" border="0" width="440" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/BuildManualFiles/HOGPAndroid/HOGPImage6.png" target="_blank">
<img src="BuildManualFiles/HOGPAndroid/HOGPImage6.png" border="0" width="440" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/HOGPAndroid/HOGPImage7.png" target="_blank">
<img src="BuildManualFiles/HOGPAndroid/HOGPImage7.png" border="0" width="440" alt="" />
</a>

**※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。**