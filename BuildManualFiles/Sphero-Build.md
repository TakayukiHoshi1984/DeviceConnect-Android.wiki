
## 目次
* [1. dConnectDeviceSpheroのBuildに必要なパッケージ](#section1)<br>
* [2. プロジェクトのImport手順](#section2)<br>
  * [2.1 Eclipse](#section2.1)<br>
     * [2.1.1 dConnectSDKAndroidのImport](#sction2.1.1)<br>
     * [2.1.2 dConnectDevicePluginSDKのImport](#section2.1.2)<br>
     * [2.1.3 dConnectDeviceSpheroのImport](#section2.1.3)<br>
     * [2.1.4 dConnectDeviceSpheroのBuild](#section2.1.4)<br>
   * [2.2 Android Studio](#section2.2)<br>
     * [2.2.1. dConnectDeviceHostのImport](#section2.2.1)<br>
     * [2.2.2. dConnectDeviceHostのBuild](#section2.2.2)<br>

## <a name="section1"> 1. Android SpheroのBuildに必要なパッケージ<br>
Android SpheroプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2"> 2. プロジェクトのImport手順<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。<br>

### <a name="section2.1"> 2.1 Eclipse<br>

#### <a name="section2.1.1"> 2.1.1 dConnectSDKAndroidのImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="SpheroAndroid/image1.png target="_blank">
<img src="SpheroAndroid/image1.png" border="0"
 width="350" height="260" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="SpheroAndroid/image2.png target="_blank">
<img src="SpheroAndroid/image2.png" border="0"
 width="350" height="340" alt="" /></a>

dConnectSDKAndroidを選択し、Finishを押してください。

<a href="SpheroAndroid/image3.png target="_blank">
<img src="SpheroAndroid/image3.png" border="0"
 width="350" height="340" alt="" /></a><br>
dConnectSDKForAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<br>
<a href="HostAndroid/dConnectSDKForAndroid.png" target="_blank">
<img src="HostAndroid/dConnectSDKForAndroid.png" border="0"
 width="400" height="263" alt="" /></a><br>
EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。

<a href="SpheroAndroid/image4.png target="_blank">
<img src="SpheroAndroid/image4.png" border="0"
 width="300" height="140" alt="" /></a>

#### <a name="section2.1.2"> 2.1.2 dConnectDevicePluginSDKのImport<br>
次に、dConnectDevicePluginSDKをImportします。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="SpheroAndroid/image5.png target="_blank">
<img src="SpheroAndroid/image5.png" border="0"
 width="400" height="280" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="SpheroAndroid/image6.png target="_blank">
<img src="SpheroAndroid/image6.png" border="0"
 width="350" height="340" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押してください。<br>
dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>
<br>
<a href="HostAndroid/dConnectDevicePluginSDK.png" target="_blank">
<img src="HostAndroid/dConnectDevicePluginSDK.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="SpheroAndroid/image7.png target="_blank">
<img src="SpheroAndroid/image7.png" border="0"
 width="350" height="320" alt="" /></a>

dConnectDevicePluginSDKがImportされます。

<a href="SpheroAndroid/image8.png target="_blank">
<img src="SpheroAndroid/image8.png" border="0"
 width="250" height="100" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認してください。

<a href="SpheroAndroid/image9.png target="_blank">
<img src="SpheroAndroid/image9.png" border="0"
 width="250" height="100" alt="" /></a>

#### エラーが消えない場合の対処方法<br>
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択する。

<a href="SpheroAndroid/image10.png target="_blank">
<img src="SpheroAndroid/image10.png" border="0"
 width="300" height="500" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroid指定フォルダが正しいか確認する。

<a href="SpheroAndroid/image11.png target="_blank">
<img src="SpheroAndroid/image11.png" border="0"
 width="400" height="380" alt="" /></a>

#### <a name="section2.1.3"> 2.1.3 Android SpheroプラグインのImport<br>
最後に、Android SpheroプラグインをImportします。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="SpheroAndroid/image12.png target="_blank">
<img src="SpheroAndroid/image12.png" border="0"
 width="350" height="260" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="SpheroAndroid/image13.png target="_blank">
<img src="SpheroAndroid/image13.png" border="0"
 width="350" height="300" alt="" /></a>

dConnectDeviceSpheroを選択し、Finishを押してください。

dConnectDeviceSpheroがImportされます。

<a href="SpheroAndroid/image14.png target="_blank">
<img src="SpheroAndroid/image14.png" border="0"
 width="350" height="340" alt="" /></a>

もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先が正しいか確認してください。

<a href="SpheroAndroid/image15.png target="_blank">
<img src="SpheroAndroid/image15.png" border="0"
 width="330" height="100" alt="" /></a>

Spheroデバイスプラグインでは、Orbotix社提供のRobot Library SDK 2.0bを使用ししています。

<a href="SpheroAndroid/image16.png target="_blank">
<img src="SpheroAndroid/image16.png" border="0"
 width="250" height="300" alt="" /></a>

Robot Library SDK 2.0bは、Sphero Developersから入手可能です。
https://developer.gosphero.com/

また、SDKの利用のサンプルコードは、Orbotix社のGithubにソースコードがあります。
https://github.com/orbotix/Sphero-Android-SDK

#### エラーが消えない場合の対処方法<br>
dConnectDeviceSpheroの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="SpheroAndroid/image17.png target="_blank">
<img src="SpheroAndroid/image17.png" border="0"
 width="350" height="640" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectDevicePluginSDKの指定フォルダが正しいか確認してください。

<a href="SpheroAndroid/image18.png target="_blank">
<img src="SpheroAndroid/image18.png" border="0"
 width="400" height="440" alt="" /></a>

#### <a name="section2.1.4"> 2.1.4 dConnectDeviceSpheroのBuild<br>

2.1.1~2.1.3まですべて終えると、下の画像のような状態になります。<br>
ここで左にあるPackage Explore内のdConnectDeviceSpheroを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。<br>

<a href="SpheroAndroid/image19.png target="_blank">
<img src="SpheroAndroid/image19.png" border="0"
 width="300" height="340" alt="" /></a>

この画面が出たらChoose a running Android deviceを選択して、インストールしたい端末を選択し、OKをクリックしてください。<br>

<a href="SpheroAndroid/image20.png target="_blank">
<img src="SpheroAndroid/image20.png" border="0"
 width="420" height="280" alt="" /></a>

### <a name="section2.2">2.2 Android Studio<br>
#### <a name="section2.2.1">2.2.1 dConnectDeviceSpheroのImport<br>

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="SpheroAndroid/SpheroImage1.png" target="_blank">
<img src="SpheroAndroid/SpheroImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceSpheroを選択してください。

dConnectDeviceSpheroは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSpheroにあります。<br>
<br>
<a href="SpheroAndroid/SpheroImage2.png" target="_blank">
<img src="SpheroAndroid/SpheroImage2.png" border="0"
 width="443" height="274" alt="" /></a>

#### <a name="section2.2.2">2.2.2 dConnectDeviceSpheroのBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="SpheroAndroid/SpheroImage3.png" target="_blank">
<img src="SpheroAndroid/SpheroImage3.png" border="0"
 width="304" height="274" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="SpheroAndroid/SpheroImage4.png" target="_blank">
<img src="SpheroAndroid/SpheroImage4.png" border="0"
 width="304" height="274" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="SpheroAndroid/SpheroImage5.png" target="_blank">
<img src="SpheroAndroid/SpheroImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="SpheroAndroid/SpheroImage6.png" target="_blank">
<img src="SpheroAndroid/SpheroImage6.png" border="0"
 width="304" height="274" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceSpheroを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="SpheroAndroid/SpheroImage7.png" target="_blank">
<img src="SpheroAndroid/SpheroImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="SpheroAndroid/SpheroImage8.png" target="_blank">
<img src="SpheroAndroid/SpheroImage8.png" border="0"
 width="304" height="274" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="SpheroAndroid/SpheroImage9.png" target="_blank">
<img src="SpheroAndroid/SpheroImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>