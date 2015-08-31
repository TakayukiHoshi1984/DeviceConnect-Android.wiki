## 目次
* [1. Android F-PLUGプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. Android Studio](#section2.1)
     * [2.1.1. dConnectDeviceFPLUGのImport](#section2.1.1)
     * [2.1.2. dConnectDeviceFPLUGのBuild](#section2.1.2)

## <a name="section1"> 1. Android F-PLUGプラグインのBuildに必要なパッケージ</a><br>
Android F-PLUGプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではAndroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1. Android Studio</a>
#### <a name="section2.1.1">2.1.1. dConnectDeviceFPLUGのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="FPLUGAndroid/F-PLUGImage001.png" target="_blank">
<img src="FPLUGAndroid/F-PLUGImage001.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceFPLUGを選択してください。<br>
dConnectDeviceFPLUGは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceFPLUGにあります。<br>
<br>
<a href="FPLUGAndroid/F-PLUGImage002.png" target="_blank">
<img src="FPLUGAndroid/F-PLUGImage002.png" border="0"
 width="443" alt="" /></a>

 dConnectDeviceFPLUGを選択すると、このようなウィンドウが表示されます。<br>
 赤く囲まれたところを押してください。<br>

 <a href="FPLUGAndroid/F-PLUGImage003.png" target="_blank">
 <img src="FPLUGAndroid/F-PLUGImage003.png" border="0"
  width="304" alt="" /></a>

#### <a name="section2.1.2">2.1.2. dConnectDeviceFPLUGのBuild</a>

 Importが終わったら、このようなウィンドウが表示されます。<br>
 赤く囲まれたところを押してください。<br>

<a href="FPLUGAndroid/F-PLUGImage004.png" target="_blank">
<img src="FPLUGAndroid/F-PLUGImage004.png" border="0"
 width="400" alt="" /></a>

 [Edit Configurations...]を選択してください。<br>

 <a href="FPLUGAndroid/F-PLUGImage005.png" target="_blank">
 <img src="FPLUGAndroid/F-PLUGImage005.png" border="0"
  width="400" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="FPLUGAndroid/F-PLUGImage006.png" target="_blank">
<img src="FPLUGAndroid/F-PLUGImage006.png" border="0"
 width="435" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="FPLUGAndroid/F-PLUGImage007.png" target="_blank">
<img src="FPLUGAndroid/F-PLUGImage007.png" border="0"
 width="400" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="FPLUGAndroid/F-PLUGImage008.png" target="_blank">
<img src="FPLUGAndroid/F-PLUGImage008.png" border="0"
 width="316" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>
