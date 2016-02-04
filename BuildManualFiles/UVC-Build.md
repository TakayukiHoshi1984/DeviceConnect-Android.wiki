
## 目次
* [1. dConnectDeviceUVCのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. dConnectDeviceUVCのImport](#section2.1)
     * [2.2. dConnectDeviceUVCのBuild](#section2.2)


##<a name="section1"> 1. Android UVCプラグインのBuildに必要なパッケージ</a>
Android UVCプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。

### <a name="section2.1">2.1. dConnectDeviceUVC のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="UVCAndroid/UVCImage1.png" target="_blank">
<img src="UVCAndroid/UVCImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceUVCを選択してください。
dConnectDeviceUVCは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceUVCにあります。<br>

<a href="UVCAndroid/UVCImage2.png" target="_blank">
<img src="UVCAndroid/UVCImage2.png" border="0" width="443" alt="" />
</a>

dConnectDeviceUVCを選択すると、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してください。

<a href="UVCAndroid/UVCImage3.png" target="_blank">
<img src="UVCAndroid/UVCImage3.png" border="0" width="304" alt="" />
</a>

### <a name="section2.2">2.2. dConnectDeviceUVC のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してください。<br>

<a href="UVCAndroid/UVCImage4.png" target="_blank">
<img src="UVCAndroid/UVCImage4.png" border="0" width="304" alt="" />
</a>

[Edit Configurations...]を選択してください。

<a href="UVCAndroid/UVCImage5.png" target="_blank">
<img src="UVCAndroid/UVCImage5.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。Launchオプションとして[Nothing]を選択してOKを押してください。

<a href="UVCAndroid/UVCImage6.png" target="_blank">
<img src="UVCAndroid/UVCImage6.png" border="0" width="380" alt="" />
</a>

そうするとこの画面に戻ります。
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="UVCAndroid/UVCImage7.png" target="_blank">
<img src="UVCAndroid/UVCImage7.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="UVCAndroid/UVCImage8.png" target="_blank">
<img src="UVCAndroid/UVCImage8.png" border="0" width="435" alt="" />
</a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>