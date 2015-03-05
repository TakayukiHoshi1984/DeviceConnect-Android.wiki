## 目次
* [1. Android HeartRateプラグインのBuildに必要なパッケージ](#section1)<br>
* [2. プロジェクトのビルド手順](#section2)<br>
   * [2.1 Android Studio](#section2.1)<br>
     * [2.1.1. dConnectDeviceHeartRateのImport](#section2.2.1)<br>
     * [2.1.2. dConnectDeviceHeartRateのBuild](#section2.2.2)<br>

## <a name="section1"> 1. Android HeartRateプラグインのBuildに必要なパッケージ<br>
Android HeartRateプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2"> 2. プロジェクトのBuild手順<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1 Android Studio
#### <a name="section2.1.1">2.1.1 dConnectDeviceHeartRateのImport

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="HeartRateAndroid/screenshot001.png" target="_blank">
<img src="HeartRateAndroid/screenshot001.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceHeartRateを選択してください。<br>
dConnectDeviceHeartRateは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHeartRateにあります。<br>
<br>
<a href="HeartRateAndroid/screenshot002.png" target="_blank">
<img src="HeartRateAndroid/screenshot002.png" border="0"
 width="443" alt="" /></a>

#### <a name="section2.1.2">2.1.2 dConnectDeviceHeartRateのBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="HeartRateAndroid/screenshot003.png" target="_blank">
<img src="HeartRateAndroid/screenshot003.png" border="0"
 width="304" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="HeartRateAndroid/screenshot004a.png" target="_blank">
<img src="HeartRateAndroid/screenshot004a.png" border="0"
 width="400" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="HeartRateAndroid/screenshot005.png" target="_blank">
<img src="HeartRateAndroid/screenshot005.png" border="0"
 width="400" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="HeartRateAndroid/screenshot004b.png" target="_blank">
<img src="HeartRateAndroid/screenshot004b.png" border="0"
 width="400" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceSpheroを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="HeartRateAndroid/screenshot006.png" target="_blank">
<img src="HeartRateAndroid/screenshot006.png" border="0"
 width="435" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="HeartRateAndroid/screenshot004c.png" target="_blank">
<img src="HeartRateAndroid/screenshot004c.png" border="0"
 width="400" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="HeartRateAndroid/screenshot007.png" target="_blank">
<img src="HeartRateAndroid/screenshot007.png" border="0"
 width="316" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

####※注意：このデバイスプラグインでは、Bluetooth Low Energyを使用しているために、AndroidOS 4.3以前のデバイスでは動作しません。