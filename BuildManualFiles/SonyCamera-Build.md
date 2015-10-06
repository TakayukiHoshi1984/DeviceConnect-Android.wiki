
## 目次
* [1. dConnectDeviceSonyCameraのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
  * [2.1. Eclipse](#section2.1)
     * [2.1.1. dConnectSDKAndroidのImport](#section2.1.1)
     * [2.1.2. dConnectDevicePluginSDKのImport](#section2.1.2)
     * [2.1.3. dConnectDeviceSonyCameraのImport](#section2.1.3)
     * [2.1.4. dConnectDeviceSonyCameraのBuild](#section2.1.4)
  * [2.2 Android Studio](#section2.2)
     * [2.2.1. dConnectDeviceSonyCameraのImport](#section2.2.1)
     * [2.2.2. dConnectDeviceSonyCameraのBuild](#section2.2.2)


## 1. dConnectDeviceSonyCameraのBuildに必要なパッケージ

dConnectDeviceSonyCameraプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## 2. プロジェクトのImport手順
### 2.1 dConnectSDKAndroidのImport
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="SonyCameraAndroid/image1.png" target="_blank">
<img src="SonyCameraAndroid/image1.png" border="0"
 width="400" height="274" alt="" /></a><br>
<br>
Android Project from Existing Codeを選択してください。<br/>
<br/>
<a href="SonyCameraAndroid/image2.png" target="_blank">
<img src="SonyCameraAndroid/image2.png" border="0"
 width="422" height="400" alt="" /></a><br/>
<br>
dConnectSDKAndroidを選択し、Finishを押します。<br>
dConnectSDKForAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<br>
<a href="HostAndroid/dConnectSDKForAndroid.png" target="_blank">
<img src="HostAndroid/dConnectSDKForAndroid.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="SonyCameraAndroid/image3.png" target="_blank">
<img src="SonyCameraAndroid/image3.png" border="0"
 width="443" height="400" alt="" /></a><br>
<br>
EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。<br>
<br>
<a href="SonyCameraAndroid/image4.png" target="_blank">
<img src="SonyCameraAndroid/image4.png" border="0"
 width="331" height="150" alt="" /></a>

### 2.2 dConnectDevicePluginSDKのImport

次に、dConnectDevicePluginSDKをImportする。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。

Eclipseのメニューから、[File]-[New]-[Project..]を選択します。<br>
<br>
<a href="SonyCameraAndroid/image5.png" target="_blank">
<img src="SonyCameraAndroid/image5.png" border="0"
 width="613" height="400" alt="" /></a><br>
<br>
Android Project from Existing Codeを選択する。<br>
<br>
<a href="SonyCameraAndroid/image6.png" target="_blank">
<img src="SonyCameraAndroid/image6.png" border="0"
 width="422" height="400" alt="" /></a><br>
<br>
dConnectDevicePluginSDKを選択し、Finishを押します。
<br>

dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>
<br>
<a href="HostAndroid/dConnectDevicePluginSDK.png" target="_blank">
<img src="HostAndroid/dConnectDevicePluginSDK.png" border="0"
 width="400" height="263" alt="" /></a><br>

<a href="SonyCameraAndroid/image7.png" target="_blank">
<img src="SonyCameraAndroid/image7.png" border="0"
 width="443" height="400" alt="" /></a><br>
<br>
dConnectDevicePluginSDKがImportされる。<br>
<br>
<a href="SonyCameraAndroid/image8.png" target="_blank">
<img src="SonyCameraAndroid/image8.png" border="0"
 width="290" height="120" alt="" /></a><br>
<br>
もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認してください。<br>
<br>
<a href="SonyCameraAndroid/image9.png" target="_blank">
<img src="SonyCameraAndroid/image9.png" border="0"
 width="290" height="120" alt="" /></a><br>

#### エラーが消えない場合の対処方法
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択します。<br>
<a href="SonyCameraAndroid/image10.png" target="_blank">
<img src="SonyCameraAndroid/image10.png" border="0"
 width="400" height="698" alt="" /></a><br>
<br>
Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroidの指定フォルダが正しいか確認してください。<br>
<br>
<a href="SonyCameraAndroid/image11.png" target="_blank">
<img src="SonyCameraAndroid/image11.png" border="0"
 width="420" height="400" alt="" /></a><br>

### 2.3 Android SonyCameraプラグインのImport

最後に、Android SonyCameraプラグインをImportします。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="SonyCameraAndroid/image12.png" target="_blank">
<img src="SonyCameraAndroid/image12.png" border="0"
 width="592" height="400" alt="" /></a><br>
<br>
Android Project from Existing Codeを選択してください。<br>
<br>
<a href="SonyCameraAndroid/image13.png" target="_blank">
<img src="SonyCameraAndroid/image13.png" border="0"
 width="422" height="400" alt="" /></a><br>
<br>
dConnectDeviceSonyCameraを選択し、Finishを押してください。<br>
<br>
<a href="SonyCameraAndroid/image14.png" target="_blank">
<img src="SonyCameraAndroid/image14.png" border="0"
 width="444" height="400" alt="" /></a><br>
<br>
dConnectDeviceSonyCameraがImportしてください。<br>
<br>
<a href="SonyCameraAndroid/image15.png" target="_blank">
<img src="SonyCameraAndroid/image15.png" border="0"
 width="291" height="120" alt="" /></a><br>
<br>
もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先が正しいか確認してください。<br>
<br>
<a href="SonyCameraAndroid/image16.png" target="_blank">
<img src="SonyCameraAndroid/image16.png" border="0"
 width="290" height="150" alt="" /></a>

本プラグインは、Sony Camera Remote API beta SDKを使用しています。<br>
Sony Camera Remote API beta SDKは、ソースコードとして、本プラグインに組み込まれています。

<a href="SonyCameraAndroid/image17.png" target="_blank">
<img src="SonyCameraAndroid/image17.png" border="0"
 width="451" height="440" alt="" /></a><br>
<br>
Sony Camera Remote API beta SDKは、下記ページよりダウンロード可能です。<br><br>
[https://developer.sony.com/downloads/all/sony-camera-remote-api-beta-sdk/](https://developer.sony.com/downloads/all/sony-camera-remote-api-beta-sdk/
)<br>
※注意：Sony Camera Remote API beta SDKは、日々更新されていますので、最新版を使用するとデバイスプラグインに組み込むことができないかもしれません。


#### エラーが消えない場合の対処方法

dConnectDeviceSonyCameraの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択します。<br>
<a href="SonyCameraAndroid/image18.png" target="_blank">
<img src="SonyCameraAndroid/image18.png" border="0"
 width="400" height="594" alt="" /></a><br>
<br>
Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectDevicePluginSDKの指定フォルダが正しいか確認してください。<br><br>
<a href="SonyCameraAndroid/image19.png" target="_blank">
<img src="SonyCameraAndroid/image19.png" border="0"
 width="491" height="400" alt="" /></a><br>

### <a name="section2.2">2.2 Android Studio<br>
####<a name="section2.2.1">2.2.1 dConnectDeviceSonyCamera のImport

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="SonyCameraAndroid/SonyCameraImage1.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDevicePebbleを選択してください。

dConnectDeviceSonyCameraは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSonyCameraにあります。<br>
<br>
<a href="SonyCameraAndroid/SonyCameraImage2.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage2.png" border="0"
 width="443" height="274" alt="" /></a>

####<a name="section2.2.2">2.2.2 dConnectDeviceSonyCamera のBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="SonyCameraAndroid/SonyCameraImage3.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage3.png" border="0"
 width="304" height="274" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="SonyCameraAndroid/SonyCameraImage4.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage4.png" border="0"
 width="304" height="274" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="SonyCameraAndroid/SonyCameraImage5.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="SonyCameraAndroid/SonyCameraImage6.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage6.png" border="0"
 width="304" height="274" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceSonyCameraを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="SonyCameraAndroid/SonyCameraImage7.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="SonyCameraAndroid/SonyCameraImage8.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage8.png" border="0"
 width="304" height="274" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="SonyCameraAndroid/SonyCameraImage9.png" target="_blank">
<img src="SonyCameraAndroid/SonyCameraImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>