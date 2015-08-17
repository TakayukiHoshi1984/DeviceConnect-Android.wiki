## 目次
* [1. Android AllJoynプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. Android Studio](#section2.1)
     * [2.1.1. dConnectDeviceAllJoynのImport](#section2.1.1)
     * [2.1.2. dConnectDeviceAllJoynのBuild](#section2.1.2)

## <a name="section1"> 1. Android AllJoynプラグインのBuildに必要なパッケージ</a><br>
Android AllJoynプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 外部SDK</a><br>
|項目|説明|
|:--|:--|
|AllJoyn Core SDK for Android|Android端末からAllJoyn機器にアクセスするためのAPIを提供するSDK。|

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1. Android Studio</a>
#### <a name="section2.1.1">2.1.1. dConnectDeviceAllJoynのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="AllJoynAndroid/screenshot001.png" target="_blank">
<img src="AllJoynAndroid/screenshot001.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceAllJoynを選択してください。<br>
dConnectDeviceAllJoynは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceAllJoynにあります。<br>
<br>
<a href="AllJoynAndroid/screenshot002.png" target="_blank">
<img src="AllJoynAndroid/screenshot002.png" border="0"
 width="443" alt="" /></a>

#### <a name="section2.1.2">2.1.2. dConnectDeviceAllJoynのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="AllJoynAndroid/screenshot003.png" target="_blank">
<img src="AllJoynAndroid/screenshot003.png" border="0"
 width="304" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="AllJoynAndroid/screenshot004a.png" target="_blank">
<img src="AllJoynAndroid/screenshot004a.png" border="0"
 width="400" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="AllJoynAndroid/screenshot005.png" target="_blank">
<img src="AllJoynAndroid/screenshot005.png" border="0"
 width="400" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="AllJoynAndroid/screenshot004b.png" target="_blank">
<img src="AllJoynAndroid/screenshot004b.png" border="0"
 width="400" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="AllJoynAndroid/screenshot006.png" target="_blank">
<img src="AllJoynAndroid/screenshot006.png" border="0"
 width="435" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="AllJoynAndroid/screenshot004c.png" target="_blank">
<img src="AllJoynAndroid/screenshot004c.png" border="0"
 width="400" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="AllJoynAndroid/screenshot007.png" target="_blank">
<img src="AllJoynAndroid/screenshot007.png" border="0"
 width="316" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>