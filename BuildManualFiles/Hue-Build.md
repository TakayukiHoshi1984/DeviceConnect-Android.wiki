
## 目次
* [1. AndroidのBuildに必要なパッケージ](#section1)<br>
* [2. プロジェクトのBuild手順](#section2)<br>
  * [2.1. Eclipse](#section2.1)<br>
     * [2.1.1. dConnectSDKAndroidのImport](#section2.1.1)<br>
     * [2.1.2. dConnectDeveicePluginSDKのImport](#section2.1.2)<br>
     * [2.1.3. dConnectDeviceHue のImport](#section2.1.3)<br>
     * [2.1.4. dConnectDeviceHue のBuild](#section2.1.4)<br>
  * [2.2 Android Studio](#section2.2)<br>
     * [2.2.1. dConnectDeviceHue のImport](#section2.2.1)<br>
     * [2.2.2. dConnectDeviceHue のBuild](#section2.2.2)<br>

##<a name="section1"> 1. dConnectDeviceHueのBuildに必要なパッケージ<br>

dConnectDeviceHueのBuildに必要なパッケージは以下の通りになります。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照|
|dConnectSDKAndroid|Androidに関連する部分のSDK|


## <a name="section2">2. dConnectDeviceHueのBuild手順<br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。<br>

### <a name="section2.1">2.1 Eclipse<br>

#### <a name="section2.1.1">2.1.1 dConnectSDKAndroidのImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="HueAndroid/image1.png" target="_blank">
<img src="HueAndroid/image1.png" border="0"
 width="400" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="HueAndroid/image2.png" target="_blank">
<img src="HueAndroid/image2.png" border="0"
 width="400" height="379" alt="" /></a>

dConncetSDKAndroidを選択し、Finishを押してください。
dConnectSDKForAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<br>
<a href="HostAndroid/dConnectSDKForAndroid.png" target="_blank">
<img src="HostAndroid/dConnectSDKForAndroid.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="HueAndroid/image3.png" target="_blank">
<img src="HueAndroid/image3.png" border="0"
 width="400" height="362" alt="" /></a>

EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。

<a href="HueAndroid/image4.png" target="_blank">
<img src="HueAndroid/image4.png" border="0"
 width="300" height="136" alt="" /></a>

#### <a name="section2.1.2">2.1.2 dConnectDevicePluginSDKのImport
次に、dConnectDevicePluginSDKをImportします。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="HueAndroid/image5.png" target="_blank">
<img src="HueAndroid/image5.png" border="0"
 width="400" height="259" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="HueAndroid/image6.png" target="_blank">
<img src="HueAndroid/image6.png" border="0"
 width="400" height="379" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押してください。
dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>
<br>
<a href="HostAndroid/dConnectDevicePluginSDK.png" target="_blank">
<img src="HostAndroid/dConnectDevicePluginSDK.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="HueAndroid/image7.png" target="_blank">
<img src="HueAndroid/image7.png" border="0"
 width="400" height="362" alt="" /></a>

dConnectDevicePluginSDKがImportされます。

<a href="HueAndroid/image8.png" target="_blank">
<img src="HueAndroid/image8.png" border="0"
 width="300" height="124" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認してください。

<a href="HueAndroid/image9.png" target="_blank">
<img src="HueAndroid/image9.png" border="0"
 width="300" height="127" alt="" /></a>

##### エラーが消えない場合の対処方法
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="HueAndroid/image10.png" target="_blank">
<img src="HueAndroid/image10.png" border="0"
 width="400" height="698" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroid指定フォルダが正しいか確認してください。

<a href="HueAndroid/image11.png" target="_blank">
<img src="HueAndroid/image11.png" border="0"
 width="400" height="381" alt="" /></a>

#### <a name="section2.1.3">2.1.3 dConnectDeviceHue のImport
最後に、Android HueプラグインをImportします。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="HueAndroid/image12.png" target="_blank">
<img src="HueAndroid/image12.png" border="0"
 width="400" height="270" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="HueAndroid/image13.png" target="_blank">
<img src="HueAndroid/image13.png" border="0"
 width="400" height="379" alt="" /></a>

dConnectDeviceHueを選択し、Finishを押してください。

<a href="HueAndroid/image14.png" target="_blank">
<img src="HueAndroid/image14.png" border="0"
 width="400" height="398" alt="" /></a>

dConnectDeviceHueがImportされます。

<a href="HueAndroid/image15.png" target="_blank">
<img src="HueAndroid/image15.png" border="0"
 width="300" height="108" alt="" /></a>

もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先が正しいか確認してください。

Hueデバイスプラグインでは、Philips社提供のHue SDKを使用しています。

<a href="HueAndroid/image16.png" target="_blank">
<img src="HueAndroid/image16.png" border="0"
 width="350" height="370" alt="" /></a>


##### エラーが消えない場合の対処方法
dConnectDeviceHueの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="HueAndroid/image17.png" target="_blank">
<img src="HueAndroid/image17.png" border="0"
 width="400" height="650" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectDevicePluginSDK指定フォルダが正しいか確認してください。

<a href="HueAndroid/image18.png" target="_blank">
<img src="HueAndroid/image18.png" border="0"
 width="400" height="326" alt="" /></a>

#### <a name="section2.1.4">2.1.4 dConnectDeviceHue のBuild

2.1.1〜2.1.3まで全て終えたら下の画像のような状態になっていると思います。
ここで左にあるPackage Explorer内のdConnectChromeCastを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。

<a href="HueAndroid/image19.png" target="_blank">
<img src="HueAndroid/image19.png" border="0"
 width="400" height="304" alt="" /></a>

この画面が出たらChoose a running Android deviceを選択して、インストールしたい端末を選択し、OKをクリックしてください。

<a href="HueAndroid/image20.png" target="_blank">
<img src="HueAndroid/image20.png" border="0"
 width="400" height="303" alt="" /></a>

### <a name="section2.2">2.2 Android Studio<br>
####<a name="section2.2.1">2.2.1 dConnectDeviceChromeCast のImport

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="HueAndroid/HueImage1.png" target="_blank">
<img src="HueAndroid/HueImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceHueを選択してください。

dConnectDeviceHueは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHueにあります。<br>
<br>
<a href="HueAndroid/HueImage2.png" target="_blank">
<img src="HueAndroid/HueImage2.png" border="0"
 width="443" height="274" alt="" /></a>

####<a name="section2.2.2">2.2.2 dConnectDeviceHue のBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="HueAndroid/HueImage3.png" target="_blank">
<img src="HueAndroid/HueImage3.png" border="0"
 width="304" height="274" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="HueAndroid/HueImage4.png" target="_blank">
<img src="HueAndroid/HueImage4.png" border="0"
 width="304" height="274" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="HueAndroid/HueImage5.png" target="_blank">
<img src="HueAndroid/HueImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="HueAndroid/HueImage6.png" target="_blank">
<img src="HueAndroid/HueImage6.png" border="0"
 width="304" height="274" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectManagerを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="HueAndroid/HueImage7.png" target="_blank">
<img src="HueAndroid/HueImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="HueAndroid/HueImage8.png" target="_blank">
<img src="HueAndroid/HueImage8.png" border="0"
 width="304" height="274" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="HueAndroid/HueImage9.png" target="_blank">
<img src="HueAndroid/HueImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>