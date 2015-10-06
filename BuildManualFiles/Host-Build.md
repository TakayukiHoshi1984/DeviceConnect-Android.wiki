
## 目次
* [1. dConnectDeviceHostのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
  * [2.1. Eclipse](#section2.1)
     * [2.1.1. dConnectSDKAndroidのImport](#section2.1.1)
     * [2.1.2. dConnectDevicePluginSDKのImport](#section2.1.2)
     * [2.1.3. dConnectDeviceHostのImport](#section2.1.3)
     * [2.1.4. dConnectDeviceHostのBuild](#section2.1.4)
  * [2.2 Android Studio](#section2.2)
     * [2.2.1. dConnectDeviceHostのImport](#section2.2.1)
     * [2.2.2. dConnectDeviceHostのBuild](#section2.2.2)


##<a name="section1"> 1. Android HostのBuildに必要なパッケージ<br>
dConnectDeviceHostのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのImport手順<br>

## <a name="section2.1">2.1 Eclipse<br>
### <a name="section2.1.1">2.1.1 dConnectSDKAndroidのImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="HostAndroid/image1.png" target="_blank">
<img src="HostAndroid/image1.png" border="0"
 width="400" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="HostAndroid/image2.png" target="_blank">
<img src="HostAndroid/image2.png" border="0"
 width="422" height="400" alt="" /></a>

dConnectSDKAndroidを選択し、Finishを押してください。
dConnectSDKForAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<br>
<a href="HostAndroid/dConnectSDKForAndroid.png" target="_blank">
<img src="HostAndroid/dConnectSDKForAndroid.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="HostAndroid/image3.png" target="_blank">
<img src="HostAndroid/image3.png" border="0"
 width="443" height="400" alt="" /></a><br>



EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。

<a href="HostAndroid/image4.png" target="_blank">
<img src="HostAndroid/image4.png" border="0"
 width="331" height="150" alt="" /></a>

### <a name="section2.1.2">2.1.2 dConnectDevicePluginSDKのImport
次に、dConnectDevicePluginSDKをImportしてください。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="HostAndroid/image5.png" target="_blank">
<img src="HostAndroid/image5.png" border="0"
 width="613" height="400" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="HostAndroid/image6.png" target="_blank">
<img src="HostAndroid/image6.png" border="0"
 width="422" height="400" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押してください。<br>

dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>
<br>
<a href="HostAndroid/dConnectDevicePluginSDK.png" target="_blank">
<img src="HostAndroid/dConnectDevicePluginSDK.png" border="0"
 width="400" height="263" alt="" /></a><br>

<a href="HostAndroid/image7.png" target="_blank">
<img src="HostAndroid/image7.png" border="0"
 width="443" height="400" alt="" /></a>

dConnectDevicePluginSDKがImportされます。

<a href="HostAndroid/image8.png" target="_blank">
<img src="HostAndroid/image8.png" border="0"
 width="290" height="120" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認してください。

<a href="HostAndroid/image9.png" target="_blank">
<img src="HostAndroid/image9.png" border="0"
 width="290" height="120" alt="" /></a>


#### エラーが消えない場合の対処方法
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="HostAndroid/image10.png" target="_blank">
<img src="HostAndroid/image10.png" border="0"
 width="400" height="698" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroid指定フォルダが正しいか確認してください。

<a href="HostAndroid/image11.png" target="_blank">
<img src="HostAndroid/image11.png" border="0"
 width="420" height="400" alt="" /></a>

#### <a name="section2.1.3">2.1.3 dConnectDeviceHostのImport
最後に、dConnectDeviceHostをImportします。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="HostAndroid/image12.png" target="_blank">
<img src="HostAndroid/image12.png" border="0"
 width="592" height="400" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="HostAndroid/image13.png" target="_blank">
<img src="HostAndroid/image13.png" border="0"
 width="422" height="400" alt="" /></a>

dConnectDeviceHostを選択し、Finishを押してください。

<a href="HostAndroid/image14.png" target="_blank">
<img src="HostAndroid/image14.png" border="0"
 width="444" height="400" alt="" /></a>

dConnectDeviceHostがImportされます。

<a href="HostAndroid/image15.png" target="_blank">
<img src="HostAndroid/image15.png" border="0"
 width="291" height="120" alt="" /></a>

もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先が正しいか確認してください。

<a href="HostAndroid/image16.png" target="_blank">
<img src="HostAndroid/image16.png" border="0"
 width="290" height="150" alt="" /></a>

#### エラーが消えない場合の対処方法
dConnectDeviceHostの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="HostAndroid/image17.png" target="_blank">
<img src="HostAndroid/image17.png" border="0"
 width="400" height="594" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectDevicePluginSDK指定フォルダが正しいか確認してください。

<a href="HostAndroid/image18.png" target="_blank">
<img src="HostAndroid/image18.png" border="0"
 width="491" height="400" alt="" /></a>

####<a name="section2.1.4">2.1.4 dConnectDeviceHostのBuild<br>

2.1.1〜2.1.3まで全て終えたら下の画像のような状態になっていると思います。
ここで左にあるPackage Explorer内のdConnectHostを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。

<a href="HostAndroid/image19.png" target="_blank">
<img src="HostAndroid/image19.png" border="0"
 width="400" height="351" alt="" /></a>

この画面が出たらChoose a running Android deviceを選択して、インストールしたい端末を選択し、OKをクリックしてください。<br>

<a href="HostAndroid/image20.png" target="_blank">
<img src="HostAndroid/image20.png" border="0"
 width="400" height="303" alt="" /></a>

### <a name="section2.2">2.2 Android Studio<br>
####<a name="section2.2.1">2.2.1 dConnectDeviceHost のImport

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="HostAndroid/HostImage1.png" target="_blank">
<img src="HostAndroid/HostImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectManagerを選択してください。
dConnectManagerは<br>
{レポジトリフォルダ}/dConnectManager/dConnectManagerにあります。<br>

<a href="HostAndroid/HostImage2.png" target="_blank">
<img src="HostAndroid/HostImage2.png" border="0"
 width="443" height="274" alt="" /></a>

####<a name="section2.2.2">2.2.2 dConnectDeviceHost のBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="HostAndroid/HostImage3.png" target="_blank">
<img src="HostAndroid/HostImage3.png" border="0"
 width="304" height="274" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="HostAndroid/HostImage4.png" target="_blank">
<img src="HostAndroid/HostImage4.png" border="0"
 width="304" height="274" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="HostAndroid/HostImage5.png" target="_blank">
<img src="HostAndroid/HostImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="HostAndroid/HostImage6.png" target="_blank">
<img src="HostAndroid/HostImage6.png" border="0"
 width="304" height="274" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectManagerを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="HostAndroid/HostImage7.png" target="_blank">
<img src="HostAndroid/HostImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="HostAndroid/HostImage8.png" target="_blank">
<img src="HostAndroid/HostImage8.png" border="0"
 width="304" height="274" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="HostAndroid/HostImage9.png" target="_blank">
<img src="HostAndroid/HostImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>