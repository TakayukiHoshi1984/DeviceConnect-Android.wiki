## 目次
* [1. Android AllJoynプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. プロジェクトのビルド手順](#section2)
     * [2.1. dConnectDeviceAllJoynのImport](#section2.1)
     * [2.2. dConnectDeviceAllJoynのBuild](#section2.2)


#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>

#### ※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1"> 1. Android AllJoynプラグインのBuildに必要なパッケージ</a>
Android AllJoynプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 外部SDK</a>
|項目|説明|
|:--|:--|
|AllJoyn Core SDK for Android|Android端末からAllJoyn機器にアクセスするためのAPIを提供するSDK。|

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1.1">2.1. dConnectDeviceAllJoynのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/AllJoynAndroid/screenshot001.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot001.png" border="0" width="364" alt="" />
</a>

dConnectDeviceAllJoynを選択してください。<br>
dConnectDeviceAllJoynは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceAllJoynにあります。

<a href="BuildManualFiles/AllJoynAndroid/screenshot002.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot002.png" border="0" width="443" alt="" />
</a>

### <a name="section2.2">2.2. dConnectDeviceAllJoynのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="BuildManualFiles/AllJoynAndroid/screenshot003.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot003.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/AllJoynAndroid/screenshot004a.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot004a.png" border="0" width="400" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/AllJoynAndroid/screenshot005.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot005.png" border="0" width="400" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/AllJoynAndroid/screenshot004b.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot004b.png" border="0" width="400" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/AllJoynAndroid/screenshot006.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot006.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/AllJoynAndroid/screenshot004c.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot004c.png" border="0" width="400" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/AllJoynAndroid/screenshot007.png" target="_blank">
<img src="BuildManualFiles/AllJoynAndroid/screenshot007.png" border="0" width="316" alt="" />
</a>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>