## 目次
* [1. dConnectChromeCastのBuildに必要なパッケージ]	(#section1)<br>
* [2. プロジェクトのBuild手順](#section2)<br>
  * [2.1 Android Studio](#section2.1)<br>
     * [2.1.1. android-support-v7-appcompat のImport](#section2.1.1)<br>
     * [2.1.2. android-support-v7-mediarouter のImport](#section2.1.2)<br>
     * [2.1.3. google-play-service_lib のImport](#section2.1.3)<br>
     * [2.1.4. dConnectDeviceChromeCast のImport](#section2.1.4)<br>
     * [2.1.5. dConnectDeviceChromeCast のBuild](#section2.1.5)<br>

##<a name="section1"> 1. dConnectChromeCastのBuildに必要なパッケージ<br>

dConnectChromeCastのBuildに必要なパッケージは以下の通りになります。<br>

|プロジェクト|説明|
|:--|:--|
|android-support-v7-appcompat|Compatibility ActionBar|
|android-support-v7-mediarouter|Compatibility MediaRouter|
|google-play-services_lib|Google Play services client jar|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. dConnectDeviceChromeCastのBuild手順<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。<br>

### <a name="section2.1">2.1 Android Studio<br>
#### <a name="section2.1.1"> 2.1.1 android-support-v7-appcompat のImport<br>

Android-support-v7-appcompatは、Android SDKのインストールフォルダの以下の<br>
{AndroidSDKのルートフォルダ}/extras/android/support/v7
にあります。

<a href="ChromeCastAndroid/android-support-v7-appcompat.png" target="_blank">
<img src="ChromeCastAndroid/android-support-v7-appcompat.png" border="0"
 width="600" height="283" alt="" /></a>

存在しない場合は、Android SDK ManagerからExtrasのAndroid Support Libraryをインストールしてください。<br>

<a href="ChromeCastAndroid/image1.png" target="_blank">
<img src="ChromeCastAndroid/image1.png" border="0"
 width="364" height="260" alt="" /></a>

#### <a name="section2.1.2">2.1.2 android-support-v7-mediarouter のImport<br>

Android-support-v7-mediarouterは、Android SDKのインストールフォルダの以下の
{AndroidSDKのルートフォルダ}/extras/android/support/v7 にあります。

<a href="ChromeCastAndroid/android-support-v7-mediarouter.png" target="_blank">
<img src="ChromeCastAndroid/android-support-v7-mediarouter.png" border="0"
 width="600" height="219" alt="" /></a>


####<a name="section2.1.3"> 2.1.3 google-play-service_lib のImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

google-play-service_libは、Android SDKのインストールフォルダの以下の<br>
{AndroidSDKのルートフォルダ}/extras/google/google_play_services<br>
にあります。

<a href="ChromeCastAndroid/google-play-service_lib.png" target="_blank">
<img src="ChromeCastAndroid/google-play-service_lib.png" border="0"
 width="500" height="246" alt="" /></a>

存在しない場合は、Android SDK ManagerからGoogle Play servicesを選択し、インストールします。<br>

<a href="ChromeCastAndroid/image11.png" target="_blank">
<img src="ChromeCastAndroid/image11.png" border="0"
 width="364" height="260" alt="" /></a>



####<a name="section2.1.4">2.1.4 dConnectDeviceChromeCast のImport

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="ChromeCastAndroid/ChromeCastImage1.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceChromeCastを選択してください。

dConnectDeviceChromeCastは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceChromeCastにあります。<br>

<a href="ChromeCastAndroid/ChromeCastImage2.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage2.png" border="0"
 width="443" height="274" alt="" /></a>

####<a name="section2.1.5">2.1.5 dConnectDeviceChromeCast のBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="ChromeCastAndroid/ChromeCastImage3.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage3.png" border="0"
 width="608" height="548" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="ChromeCastAndroid/ChromeCastImage4.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage4.png" border="0"
 width="608" height="548" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="ChromeCastAndroid/ChromeCastImage5.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="ChromeCastAndroid/ChromeCastImage6.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage6.png" border="0"
 width="608" height="548" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceChromeCastを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="ChromeCastAndroid/ChromeCastImage7.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="ChromeCastAndroid/ChromeCastImage8.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage8.png" border="0"
 width="608" height="548" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="ChromeCastAndroid/ChromeCastImage9.png" target="_blank">
<img src="ChromeCastAndroid/ChromeCastImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>