
## 目次
* [1. dConnectDeviceHostのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. dConnectDeviceHostのImport](#section2.1)
     * [2.2. dConnectDeviceHostのBuild](#section2.2)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


##<a name="section1"> 1. Android HostのBuildに必要なパッケージ</a>
dConnectDeviceHostのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。

### <a name="section2.1">2.1. dConnectDeviceHost のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/HostAndroid/HostImage1.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceHostを選択してください。
dConnectDeviceHostは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHostにあります。<br>

<a href="BuildManualFiles/HostAndroid/HostImage2.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage2.png" border="0" width="443" alt="" />
</a>

### <a name="section2.2">2.2. dConnectDeviceHost のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="BuildManualFiles/HostAndroid/HostImage3.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage3.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/HostAndroid/HostImage4.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage4.png" border="0" width="304" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/HostAndroid/HostImage5.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/HostAndroid/HostImage6.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage6.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/HostAndroid/HostImage7.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage7.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/HostAndroid/HostImage8.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage8.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/HostAndroid/HostImage9.png" target="_blank">
<img src="BuildManualFiles/HostAndroid/HostImage9.png" border="0" width="316" alt="" />
</a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>