
## 目次
* [1. dConnectDeviceWearのBuildに必要なパッケージ](#section1)
* [2. dConnectDeviceWearのBuild手順](#section2)
  * [2.1 Eclipse](#section2.1)
     * [2.1.1 dConnectSDKAndroidのImport](#section2.1.1)
     * [2.1.2 dConnectDevicePluginSDKのImport](#section2.1.2)
     * [2.1.3 google-play-services_libのImport](#section2.1.3)
     * [2.1.4 dConnectDeviceWearのImport](#section2.1.4)
     * [2.1.5 dConnectDeviceWearのBuild](#section2.1.5)
  * [2.2 Android Studio](#section2.2)
     * [2.2.1 dConnectDeviceWearのImport](#section2.2.1)
     * [2.2.2 dConnectDeviceWearのBuild](#section2.2.2)
  * [2.3 dConnectWearWatchのBuild手順](#section2.3)

## <a name="section1"> 1. dConnectDeviceWearのBuildに必要なパッケージ<br>

dConnectDeviceWearのBuildに必要なパッケージは以下の通りになります。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK( Rev 20以降のAndroid Support Libraryのandroid-support-v4.jar が必要)|
|google-play-services_lib|Rev 19以降のGoogle Play Serviceライブラリ|

## <a name="section2"> 2. dConnectDeviceWearのBuild手順<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。<br>

### <a name="section2.1"> 2.1 Eclipse<br>

#### <a name="section2.1.1"> 2.1.1 dConnectSDKAndroidのImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="WearAndroid/image1.png target="_blank">
<img src="WearAndroid/image1.png" border="0"
 width="380" height="260" alt="" /></a>

Android Project from Existing Codeを選択します。<br>

<a href="WearAndroid/image2.png target="_blank">
<img src="WearAndroid/image2.png" border="0"
 width="280" height="260" alt="" /></a>

dConnectSDKAndroidを選択し、Finishを押してください。<br>
※ディレクトリ名はdConnectSDKForAndroidとなっている点に注意してください。<br>
dConnectSDKForAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<br>
<a href="HostAndroid/dConnectSDKForAndroid.png" target="_blank">
<img src="HostAndroid/dConnectSDKForAndroid.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="WearAndroid/image3.png target="_blank">
<img src="WearAndroid/image3.png" border="0"
 width="300" height="280" alt="" /></a>

EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。<br>

<a href="WearAndroid/image4.png target="_blank">
<img src="WearAndroid/image4.png" border="0"
 width="380" height="160" alt="" /></a>


#### <a name="section2.1.2"> 2.1.2 dConnectDevicePluginSDKのImport<br>
次に、dConnectDevicePluginSDKをImportします。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。<br>

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="WearAndroid/image8.png target="_blank">
<img src="WearAndroid/image8.png" border="0"
 width="400" height="300" alt="" /></a>

Android Project from Existing Codeを選択してください。<br>

<a href="WearAndroid/image9.png target="_blank">
<img src="WearAndroid/image9.png" border="0"
 width="320" height="300" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押します。<br>
dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>
<br>
<a href="HostAndroid/dConnectDevicePluginSDK.png" target="_blank">
<img src="HostAndroid/dConnectDevicePluginSDK.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="WearAndroid/image10.png target="_blank">
<img src="WearAndroid/image10.png" border="0"
 width="420" height="340" alt="" /></a>
 
dConnectDevicePluginSDKがImportされます。<br>

<a href="WearAndroid/image11.png target="_blank">
<img src="WearAndroid/image11.png" border="0"
 width="220" height="100" alt="" /></a>
 
もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認します。<br>

<a href="WearAndroid/image12.png target="_blank">
<img src="WearAndroid/image12.png" border="0"
 width="220" height="100" alt="" /></a>
 
#### エラーが消えない場合の対処方法
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。<br>

<a href="WearAndroid/image13.png target="_blank">
<img src="WearAndroid/image13.png" border="0"
 width="300" height="500" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroid指定フォルダが正しいか確認してください。<br>

<a href="WearAndroid/image14.png target="_blank">
<img src="WearAndroid/image14.png" border="0"
 width="360" height="360" alt="" /></a>
 
### <a name="section2.1.3"> 2.1.3 google-play-services_libのImport<br>
Android Wearでは、AndroidデバイスとWearデバイス間の通信は、Google Play Serviceを用いておこないます。そのため、開発にもGoogle Play Serviceのライブラリが必要になります。<br>

Google Play Serviceのプロジェクトは、下記のフォルダよりImportしてください。<br>
/sdk/extras/google/google_play_services/libproject/google-play-services_lib<br>

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="WearAndroid/image15.png target="_blank">
<img src="WearAndroid/image15.png" border="0"
 width="440" height="300" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="WearAndroid/image16.png target="_blank">
<img src="WearAndroid/image16.png" border="0"
 width="400" height="380" alt="" /></a>
 
下記フォルダより、Google Play Serviceを選択してください。
/sdk/extras/google/google_play_services/libproject/google-play-services_lib

<a href="WearAndroid/image17.png target="_blank">
<img src="WearAndroid/image17.png" border="0"
 width="380" height="380" alt="" /></a>

EclipseのPackage Explorerに、google-play-services_libが追加されます。

<a href="WearAndroid/image18.png target="_blank">
<img src="WearAndroid/image18.png" border="0"
 width="300" height="100" alt="" /></a>
 
### <a name="section2.1.4"> 2.1.4 dConnectDeviceWearのImport<br>
最後に、dConnectDeviceWearをImportします。<br>

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="WearAndroid/image19.png target="_blank">
<img src="WearAndroid/image19.png" border="0"
 width="420" height="300" alt="" /></a>
 
Android Project from Existing Codeを選択してください。<br>

<a href="WearAndroid/image20.png target="_blank">
<img src="WearAndroid/image20.png" border="0"
 width="360" height="360" alt="" /></a>
 
dConnectDeviceWearを選択し、Finishを押してください。<br>

<a href="WearAndroid/image21.png target="_blank">
<img src="WearAndroid/image21.png" border="0"
 width="360" height="360" alt="" /></a>
 
dConnectDeviceWearがImportされます。<br>

もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先が正しいか確認してください。<br>

### <a name="section2.1.5"> 2.1.5 dConnectDeviceWearのBuild<br>

2.1.1~2.1.4まですべて終えると、下の画像のような状態になります。<br>
ここで左にあるPackage Explore内のdConnectDeviceSpheroを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。<br>

<a href="WearAndroid/image22.png target="_blank">
<img src="WearAndroid/image22.png" border="0"
 width="380" height="220" alt="" /></a>

この画面が出たらChoose a running Android deviceを選択して、インストールしたい端末を選択し、OKをクリックしてください。<br>

<a href="WearAndroid/image23.png target="_blank">
<img src="WearAndroid/image23.png" border="0"
 width="480" height="380" alt="" /></a>

### <a name="section2.2">2.2 Android Studio<br>

#### <a name="section2.2.1">2.2.1 dConnectDeviceWear のImport

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="WearAndroid/WearImage1.png" target="_blank">
<img src="WearAndroid/WearImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceWearを選択してください。

dConnectDeviceWearは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceWearにあります。<br>
<br>
<a href="WearAndroid/WearImage2.png" target="_blank">
<img src="WearAndroid/WearImage2.png" border="0"
 width="443" height="274" alt="" /></a>

####<a name="section2.2.2">2.2.2 dConnectDeviceWear のBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="WearAndroid/WearImage3.png" target="_blank">
<img src="WearAndroid/WearImage3.png" border="0"
 width="304" height="274" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="WearAndroid/WearImage4.png" target="_blank">
<img src="WearAndroid/WearImage4.png" border="0"
 width="304" height="274" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="WearAndroid/WearImage5.png" target="_blank">
<img src="WearAndroid/WearImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="WearAndroid/WearImage6.png" target="_blank">
<img src="WearAndroid/WearImage6.png" border="0"
 width="304" height="274" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceWearを選択すると右側のような画面が出てきます。<br>
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="WearAndroid/WearImage7.png" target="_blank">
<img src="WearAndroid/WearImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="WearAndroid/WearImage8.png" target="_blank">
<img src="WearAndroid/WearImage8.png" border="0"
 width="304" height="274" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="WearAndroid/WearImage9.png" target="_blank">
<img src="WearAndroid/WearImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

## <a name="section2.3">2.3 dConnectWearWatchのBuild手順<br>
 dConnectDeviceWearは、AndroidWearを操作するためのアプリとしてdConnectWearWatchというアプリをビルドし、AndroidWearにインストールする必要があります。<br>
  dConnectWearWatchのBuild手順については、[こちら](https://github.com/DeviceConnect/DeviceConnect-Common/wiki/1.2.AndroidWear)を参照してください。<br>
<b>Android側とAndroidWear側のアプリは、それぞれ同じ証明書を使ったものでしか通信を行うことができないため、注意してください。</b>