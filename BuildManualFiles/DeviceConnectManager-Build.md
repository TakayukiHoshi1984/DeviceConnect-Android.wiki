## 目次
* [1. dConnectManagerのBuildに必要なパッケージ](#section1)<br>
* [2. dConnectManagerのBuild手順](#section2)<br>
 * [2.1. Eclipse](#section2.1)<br>
    * [2.1.1. dConnectSDKAndroidのImport](#section2.1.1)<br>
    * [2.1.2. dConnectDevicePluginSDKのImport](#section2.1.2)<br>
    * [2.1.3. dConnectServerNanoHttpd のImport](#section2.1.3)<br>
    * [2.1.4. dConnectManagerのImport](#section2.1.4)<br>
    * [2.1.5. dConnectManagerのBuild](#section2.1.5)<br>
 * [2.2. Android Studio](#section2.2)<br>
    * [2.2.1. dConnectManagerのImport](#section2.2.1)<br>
    * [2.2.2. dConnectManagerのBuild](#section2.2.2)<br>

## <a name="section1"> 1. dConnectManagerのBuildに必要なパッケージ<br>

dConnectManagerのBuildに必要なパッケージは、以下の通りです。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectSDKAndroid|Androidに関する部分のSDK。|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。<br>上記のdConnectSDKAndroidをAndroidライブラリとして参照。|
|dConnectServerNanoHttpd|Device Connectサーバの実装。|

## <a name="section2">2. dConnectManagerのBuild手順<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。
本書では、androidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。

### <a name="section2.1">2.1 Eclipse<br>

####<a name="section2.1.1">2.1.1 dConnectSDKAndroidのImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="img_DeviceConnectManager/image1.png" target="_blank">
<img src="img_DeviceConnectManager/image1.png" border="0"
 width="400" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。<br>

<a href="img_DeviceConnectManager/image2.png" target="_blank">
<img src="img_DeviceConnectManager/image2.png" border="0"
 width="289" height="274" alt="" /></a>

dConnectSDKAndroidを選択し、Finishを押してください。<br>
※ディレクトリ名はdConnectSDKForAndroidとなっている点に注意してください。<br>
dConnectSDKForAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<a href="img_DeviceConnectManager/dConnectSDKForAndroid.png" target="_blank">
<img src="img_DeviceConnectManager/dConnectSDKForAndroid.png" border="0"
 width="443" height="274" alt="" /></a>

<a href="img_DeviceConnectManager/image3.png" target="_blank">
<img src="img_DeviceConnectManager/image3.png" border="0"
 width="302" height="274" alt="" /></a>

EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。<br>

<a href="img_DeviceConnectManager/image4.png" target="_blank">
<img src="img_DeviceConnectManager/image4.png" border="0"
 width="302" height="137" alt="" /></a>

#### <a name="section2.1.2">2.1.2 dConnectDevicePluginSDKのImport<br>
次に、dConnectDevicePluginSDKをImportします。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。<br>

Eclipseのメニューから、[File]-[New]-[Project...]を選択してください。<br>

<a href="img_DeviceConnectManager/image5.png" target="_blank">
<img src="img_DeviceConnectManager/image5.png" border="0"
 width="423" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。<br>

<a href="img_DeviceConnectManager/image6.png" target="_blank">
<img src="img_DeviceConnectManager/image6.png" border="0"
 width="289" height="274" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押します。<br>

<a href="img_DeviceConnectManager/dConnectDevicePluginSDK.png" target="_blank">
<img src="img_DeviceConnectManager/dConnectDevicePluginSDK.png" border="0"
 width="443" height="274" alt="" /></a>

※dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>

<a href="img_DeviceConnectManager/image7.png" target="_blank">
<img src="img_DeviceConnectManager/image7.png" border="0"
 width="303" height="274" alt="" /></a>

dConnectDevicePluginSDKがImportされます。<br>

<a href="img_DeviceConnectManager/image8.png" target="_blank">
<img src="img_DeviceConnectManager/image8.png" border="0"
 width="283" height="113" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認してください。<br>

<a href="img_DeviceConnectManager/image9.png" target="_blank">
<img src="img_DeviceConnectManager/image9.png" border="0"
 width="272" height="115" alt="" /></a>

##### エラーが消えない場合の対処方法<br>
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。<br>

<a href="img_DeviceConnectManager/image10.png" target="_blank">
<img src="img_DeviceConnectManager/image10.png" border="0"
 width="157" height="274" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroid指定フォルダが正しいか確認してください。<br>

<a href="img_DeviceConnectManager/image11.png" target="_blank">
<img src="img_DeviceConnectManager/image11.png" border="0"
 width="288" height="274" alt="" /></a>

####<a name="section2.1.3"> 2.1.3 dConnectServerNanoHttpdのimport<br>
dConnectServerNanoHttpdをImportします。<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="img_DeviceConnectManager/image1.png" target="_blank">
<img src="img_DeviceConnectManager/image1.png" border="0"
 width="400" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。<br>

<a href="img_DeviceConnectManager/image2.png" target="_blank">
<img src="img_DeviceConnectManager/image2.png" border="0"
 width="289" height="274" alt="" /></a>

dConnectServerNanoHttpdを選択し、Finishを押します。<br>
※dConnectServerNanoHttpdは<br>
{レポジトリフォルダ}/dConnectManager/dConnectServerNanoHttpdにあります。<br>

<a href="img_DeviceConnectManager/dConnectServerNanoHttpd.png" target="_blank">
<img src="img_DeviceConnectManager/dConnectServerNanoHttpd.png" border="0"
 width="443" height="274" alt="" /></a>

dConnectServerNanoHttpdがImportされます。<br>

<a href="img_DeviceConnectManager/image18.png" target="_blank">
<img src="img_DeviceConnectManager/image18.png" border="0"
 width="259" height="137" alt="" /></a>

####<a name="section2.1.4"> 2.1.4 dConnectManagerのImport<br>
最後にdConnectManagerをimportします。<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="img_DeviceConnectManager/image12.png" target="_blank">
<img src="img_DeviceConnectManager/image12.png" border="0"
 width="405.45" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。<br>

<a imgimg_DeviceConnectManager/image13.png" target="_blank">
<img src="img_DeviceConnectManager/image13.png" border="0"
 width="288.84" height="274" alt="" /></a>

dConnectManagerを選択し、Finishを押します。<br>

<a href="img_DeviceConnectManager/image14.png" target="_blank">
<img src="img_DeviceConnectManager/image14.png" border="0"
 width="275.49" height="274" alt="" /></a>

dConnectManagerは<br>
{フォルダ}/dConnectManager/dConnectManagerにあります。<br>
<a href="img_DeviceConnectManager/dConnectManager.png" target="_blank">
<img src="img_DeviceConnectManager/dConnectManager.png" border="0"
 width="443" height="274" alt="" /></a>

dConnectManagerがimportされます。<br>

<a href="img_DeviceConnectManager/image15.png" target="_blank">
<img src="img_DeviceConnectManager/image15.png" border="0"
 width="293" height="86" alt="" /></a>

もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先が正しいか確認してください。<br>

##### エラーが消えない場合の対処方法<br>
dConnectDeviceHueの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。<br>

<a href="img_DeviceConnectManager/image16.png" target="_blank">
<img src="img_DeviceConnectManager/image16.png" border="0"
 width="185" height="274" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectDevicePluginSDK指定フォルダが正しいか確認してください。<br>

<a href="img_DeviceConnectManager/image17.png" target="_blank">
<img src="img_DeviceConnectManager/image17.png" border="0"
 width="337" height="274" alt="" /></a>

#### <a name="section2.1.5"> 2.1.5 dConnectManagerのBuild<br>

2.1.1〜2.1.4まで全て終えたら下の画像のような状態になっていると思います。<br>
ここで左にあるPackage Explorer内のdConnectManagerを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。<br>

<a href="img_DeviceConnectManager/image20.png" target="_blank">
<img src="img_DeviceConnectManager/image20.png" border="0"
 width="434" height="274" alt="" /></a>

この画面が出たらChoose a running Android deviceを選択して、インストールしたい端末を選択し、OKをクリックしてください。<br>

<a href="img_DeviceConnectManager/image21.png" target="_blank">
<img src="img_DeviceConnectManager/image21.png" border="0"
 width="362" height="274" alt="" /></a>

###<a name="section2.2"> 2.2 Android Studio<br>
###<a name="section2.2.1"> 2.2.1 dConnectManagerのImport<br>
まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="img_DeviceConnectManager/ManagerImage1.png" target="_blank">
<img src="img_DeviceConnectManager/ManagerImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectManagerを選択してください。

dConnectManagerは<br>
{レポジトリフォルダ}/dConnectManager/dConnectManagerにあります。<br>

<a href="img_DeviceConnectManager/dConnectManager.png" target="_blank">
<img src="img_DeviceConnectManager/dConnectManager.png" border="0"
 width="443" height="274" alt="" /></a>

###<a name="section2.2.2"> 2.2.2 dConnectManagerのBuild<br>
Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="img_DeviceConnectManager/ManagerImage3.png" target="_blank">
<img src="img_DeviceConnectManager/ManagerImage3.png" border="0"
 width="304" height="274" alt="" /></a>

下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="img_DeviceConnectManager/ManagerImage4.png" target="_blank">
<img src="img_DeviceConnectManager/ManagerImage4.png" border="0"
 width="304" height="274" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="img_DeviceConnectManager/ManagerImage5.png" target="_blank">
<img src="img_DeviceConnectManager/ManagerImage5.png" border="0"
 width="380" height="93" alt="" /></a>

そうするとこの画面に戻ります。
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="img_DeviceConnectManager/ManagerImage8.png" target="_blank">
<img src="img_DeviceConnectManager/ManagerImage8.png" border="0"
 width="304" height="274" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="img_DeviceConnectManager/ManagerImage9.png" target="_blank">
<img src="img_DeviceConnectManager/ManagerImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>
