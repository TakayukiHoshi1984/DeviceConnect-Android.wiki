
## 目次
* [1. dConnectDeviceSonyCameraのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
   * [2.1. dConnectDeviceSonyCameraのImport](#section2.1)
   * [2.2. dConnectDeviceSonyCameraのBuild](#section2.2)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1">1. dConnectDeviceSonyCameraのBuildに必要なパッケージ</a>

dConnectDeviceSonyCameraプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのImport手順</a>
### <a name="section2.1">2.1 dConnectDeviceSonyCamera のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage1.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage1.png" border="0" width="364" alt="" />
</a>

dConnectDevicePebbleを選択してください。<br>
dConnectDeviceSonyCameraは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSonyCameraにあります。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage2.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage2.png" border="0" width="443" alt="" />
</a>

### <a name="section2.2">2.2 dConnectDeviceSonyCamera のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage3.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage3.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage4.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage4.png" border="0" width="304" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage5.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage6.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage6.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceSonyCameraを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage7.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage7.png" border="0" width="435"alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage8.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage8.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/SonyCameraAndroid/SonyCameraImage9.png" target="_blank">
<img src="BuildManualFiles/SonyCameraAndroid/SonyCameraImage9.png" border="0" width="316" alt="" />
</a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>