
## 目次
* [1. dConnectDeviceUVCのBuildに必要なパッケージ](#section1)
     * [1.1. Device Connect SDK](#section1.1)
     * [1.2. 外部ライブラリ](#section1.2)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. Android Studioの設定](#section2.1)
     * [2.2. Android NDKのインストール](#section2.2)
     * [2.3. dConnectDeviceUVCのImport](#section2.3)
     * [2.4. dConnectDeviceUVCのBuild](#section2.4)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


##<a name="section1"> 1. Android UVCプラグインのBuildに必要なパッケージ</a>
Android UVCプラグインのBuildに必要なパッケージは以下の通りになります。なお、本プラグインのプロジェクト設定では以下のパッケージは自動的にインポートされるため、手動でインポートする必要はありません。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 依存するライブラリ</a><br>

|項目|説明|
|:--|:--|
|<a href="https://github.com/saki4510t/UVCCamera">UVCCamera</a>|UVCデバイスとの通信用ライブラリ。（USBカメラの映像をJava側へ通知するように改修済み）|

## <a name="section2">2. プロジェクトのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。

以下、Android Studio 1.5.1でのビルド手順です。それ以外のバージョンでは手順が変わる可能性がありますので、ご注意ください。

### <a name="section2.1">2.1. Android Studioの設定</a>

Android Studioを起動し、下記のメニューを開いてください。

Preferences... > Appearance & Befavor > System Settings > Android SDK

Android SDK Locationが未設定の場合は、「Edit」をクリックしてください。以降、Android Studio上の案内に従って、Android SDK Locationを設定してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage_AndroidSDKLocation.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage_AndroidSDKLocation.png" border="0" width="364" alt="" />
</a>

設定済みの場合は、次節の手順へスキップしてください。

### <a name="section2.2">2.2. Android NDKのインストール</a>

本プラグインはJNIを使用しているため、Android NDKが必要となります。
すでにNDKをインストールしている場合は、次節の手順へスキップしてください。未インストールの場合は下記の手順によりインストールしてください。

まず、前節と同様、Android Studioの下記のメニューを開いてください。

Preferences... > Appearance & Befavor > System Settings > Android SDK

次に、SDK Toolsタブを開いてください。下記の画像のように、Android NDKのステータスが「Not Installed」の場合は、インストールする必要があります。Android NDKのチェックボックスをクリックし、OKを押してインストールを開始してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage_AndroidNDKStatus.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage_AndroidNDKStatus.png" border="0" width="364" alt="" />
</a>

OKを押すと、インストールして良いかどうかの確認ダイアログが表示されますので、OKを押してください。

インストールが正常に終了した場合、下記の画像のように表示されます。Finishを押してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage_AndroidNDKInstalled.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage_AndroidNDKInstalled.png" border="0" width="364" alt="" />
</a>

### <a name="section2.3">2.3. dConnectDeviceUVC のImport</a>

まずAndroid Studioを一度終了し、再起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage1.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceUVCを選択してください。
dConnectDeviceUVCは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceUVCにあります。<br>

<a href="BuildManualFiles/UVCAndroid/UVCImage2.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage2.png" border="0" width="443" alt="" />
</a>

dConnectDeviceUVCを選択すると、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage3.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage3.png" border="0" width="304" alt="" />
</a>

### <a name="section2.4">2.4. dConnectDeviceUVC のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してください。<br>

<a href="BuildManualFiles/UVCAndroid/UVCImage4.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage4.png" border="0" width="304" alt="" />
</a>

[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage5.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage5.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。Launchオプションとして[Nothing]を選択してOKを押してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage6.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage6.png" border="0" width="380" alt="" />
</a>

そうするとこの画面に戻ります。
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/UVCAndroid/UVCImage7.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage7.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/UVCAndroid/UVCImage8.png" target="_blank">
<img src="BuildManualFiles/UVCAndroid/UVCImage8.png" border="0" width="435" alt="" />
</a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>