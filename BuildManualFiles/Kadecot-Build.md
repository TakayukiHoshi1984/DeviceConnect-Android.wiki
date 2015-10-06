## 目次
* [1. Android KadecotプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. Android Studio](#section2.1)
     * [2.1.1. dConnectDeviceKadecotのImport](#section2.1.1)
     * [2.1.2. dConnectDeviceKadecotのBuild](#section2.1.2)

## <a name="section1"> 1. Android KadecotプラグインのBuildに必要なパッケージ</a><br>
Android KadecotプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、ここではAndroidフォルダにプロジェクトがチェックアウトされていることを前提で説明を行います。<br>

### <a name="section2.1">2.1. Android Studio</a>
#### <a name="section2.1.1">2.1.1. dConnectDeviceKadecotのImport</a>

Android Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="KadecotAndroid/KadecotImage001.png" target="_blank">
<img src="KadecotAndroid/KadecotImage001.png" border="0"
 width="500" height="350" alt="" /></a>

dConnectDeviceKadecotを選択してください。<br>
dConnectDeviceKadecotは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceKadecotにあります。<br>
<br>
<a href="KadecotAndroid/KadecotImage002.png" target="_blank">
<img src="KadecotAndroid/KadecotImage002.png" border="0"
 width="500" alt="" /></a>

 dConnectDeviceKadecotを選択すると、以下のようなウィンドウが表示されます。<br>
 「OK」を押してください。<br>

 <a href="KadecotAndroid/KadecotImage003.png" target="_blank">
 <img src="KadecotAndroid/KadecotImage003.png" border="0"
  width="304" alt="" /></a>

#### <a name="section2.1.2">2.1.2. dConnectDeviceKadecotのBuild</a>

 Importが終了すると、このようなウィンドウが表示されます。<br>
 赤く囲まれたところを押してください。<br>

<a href="KadecotAndroid/KadecotImage004.png" target="_blank">
<img src="KadecotAndroid/KadecotImage004.png" border="0"
 width="400" alt="" /></a>

 [Edit Configurations...]を選択してください。<br>

 <a href="KadecotAndroid/KadecotImage005.png" target="_blank">
 <img src="KadecotAndroid/KadecotImage005.png" border="0"
  width="400" alt="" /></a>

新しくウィンドウが表示されます。まず左側のAndroid Application内のappを選択すると右側のような画面が表示されます。<br>
ここで、[Do not launch Activity]を選択して「OK」を押してください。<br>

<a href="KadecotAndroid/KadecotImage006.png" target="_blank">
<img src="KadecotAndroid/KadecotImage006.png" border="0"
 width="400" alt="" /></a>

前の画面に表示が戻ります。<br>
この状態になりましたら赤く囲まれているRunボタンを押してください。<br>

<a href="KadecotAndroid/KadecotImage007.png" target="_blank">
<img src="KadecotAndroid/KadecotImage007.png" border="0"
 width="400" alt="" /></a>

その後、以下のような画面が表示されますので、[Choose a running device]を選択して、インストールしたい端末を選んで「OK」を押してください。<br>

<a href="KadecotAndroid/KadecotImage008.png" target="_blank">
<img src="KadecotAndroid/KadecotImage008.png" border="0"
 width="400" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>
