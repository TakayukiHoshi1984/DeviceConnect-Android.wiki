
## 目次
* [1. dConnectIRKitのBuildに必要なパッケージ](#section1)<br>
* [2. プロジェクトのImport手順](#section2)<br>
  * [2.1. Eclipse](#section2.1)<br>
    * [2.1.1. dConnectSDKAndroidのImport](#section2.1.1)<br>
    * [2.1.2. dConnectDevicePluginSDKのImport](#section2.1.2)<br>
    * [2.1.3. dConnectDeviceIrKitのImport](#section2.1.3)<br>
    * [2.1.4. dConnectDeviceIrKitのBuild](#section2.1.4)<br>
  * [2.2 Android Studio](#section2.2)<br>
    * [2.2.1. dConnectDeviceIrKitのImport](#section2.2.1)<br>
    * [2.2.2. dConnectDeviceIrKitのBuild](#section2.2.2)<br>
* [3. IRKitのAPI Keyの取得方法](#section3)<br>

## <a name="section1">1. dConnectIRKitのBuildに必要なパッケージ
dConnectIRKitのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのImport手順

### <a name="section2.1">2.1 Eclipse<br>

### <a name="section2.1.1">2.1.1 dConnectSDKAndroidのImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="IRKItAndroid/image1.png" target="_blank">
<img src="IRKItAndroid/image1.png" border="0"
 width="400" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="IRKItAndroid/image2.png" target="_blank">
<img src="IRKItAndroid/image2.png" border="0"
 width="400" height="379" alt="" /></a>

dConnectSDKAndroidを選択し、Finishを押してください。<br>
dConnectSDKForAndroidは
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<br>
<a href="HostAndroid/dConnectSDKForAndroid.png" target="_blank">
<img src="HostAndroid/dConnectSDKForAndroid.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="IRKItAndroid/image3.png" target="_blank">
<img src="IRKItAndroid/image3.png" border="0"
 width="400" height="362" alt="" /></a>

EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。

<a href="IRKItAndroid/image4.png" target="_blank">
<img src="IRKItAndroid/image4.png" border="0"
 width="400" height="182" alt="" /></a>

### <a name="section2.1.2">2.1.2 dConnectDevicePluginSDKのImport
次に、dConnectDevicePluginSDKをImportしてください。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="IRKItAndroid/image5.png" target="_blank">
<img src="IRKItAndroid/image5.png" border="0"
 width="400" height="259" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="IRKItAndroid/image6.png" target="_blank">
<img src="IRKItAndroid/image6.png" border="0"
 width="400" height="379" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押してください。
dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>
<br>
<a href="HostAndroid/dConnectDevicePluginSDK.png" target="_blank">
<img src="HostAndroid/dConnectDevicePluginSDK.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="IRKItAndroid/image7.png" target="_blank">
<img src="IRKItAndroid/image7.png" border="0"
 width="400" height="362" alt="" /></a>

dConnectDevicePluginSDKがImportされます。

<a href="IRKItAndroid/image8.png" target="_blank">
<img src="IRKItAndroid/image8.png" border="0"
 width="300" height="124" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認してください。

<a href="IRKItAndroid/image9.png" target="_blank">
<img src="IRKItAndroid/image9.png" border="0"
 width="300" height="127" alt="" /></a>

#### エラーが消えない場合の対処方法
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="IRKItAndroid/image10.png" target="_blank">
<img src="IRKItAndroid/image10.png" border="0"
 width="400" height="698" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroid指定フォルダが正しいか確認してください。

<a href="IRKItAndroid/image11.png" target="_blank">
<img src="IRKItAndroid/image11.png" border="0"
 width="400" height="381" alt="" /></a>

### <a name="section2.1.3">2.1.3 Android IRKitプラグインのImport<br>
最後に、Android IRKitプラグインをImportします。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="IRKItAndroid/image12.png" target="_blank">
<img src="IRKItAndroid/image12.png" border="0"
 width="400" height="270" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="IRKItAndroid/image13.png" target="_blank">
<img src="IRKItAndroid/image13.png" border="0"
 width="400" height="379" alt="" /></a>

<a href="IRKItAndroid/image14.png" target="_blank">
<img src="IRKItAndroid/image14.png" border="0"
 width="400" height="397" alt="" /></a>

dConnectDeviceIRKitを選択し、Finishを押してください。

dConnectDeviceIRKitがImportされます。

<a href="IRKItAndroid/image15.png" target="_blank">
<img src="IRKItAndroid/image15.png" border="0"
 width="300" height="91" alt="" /></a>

もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先が正しいか確認してください。

#### エラーが消えない場合の対処方法
dConnectDeviceIRKitの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="IRKItAndroid/image16.png" target="_blank">
<img src="IRKItAndroid/image16.png" border="0"
 width="400" height="651" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectDevicePluginSDK指定フォルダが正しいか確認してください。

<a href="IRKItAndroid/image17.png" target="_blank">
<img src="IRKItAndroid/image17.png" border="0"
 width="400" height="326" alt="" /></a>

### <a name="section2.1.4">2.1.4 Android IRKitプラグインのBuild<br>

2.1.1〜2.1.3まで全て終えたら下の画像のような状態になっていると思います。<br>
ここで左にあるPackage Explorer内のdConnectIを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。<br>

<a href="IRKItAndroid/image18.png" target="_blank">
<img src="IRKItAndroid/image18.png" border="0"
 width="400" height="304" alt="" /></a>

この画面が出たらChoose a running Android deviceを選択して、インストールしたい端末を選択し、OKをクリックしてください。<br>

<a href="IRKItAndroid/image19.png" target="_blank">
<img src="IRKItAndroid/image19.png" border="0"
 width="400" height="303" alt="" /></a>

### <a name="section2.2">2.2 Android Studio<br>
####<a name="section2.2.1">2.2.1 dConnectDeviceIrKit のImport

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="IRKItAndroid/IrkitImage1.png" target="_blank">
<img src="IRKItAndroid/IrkitImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDeviceIrKitを選択してください。

dConnectDeviceIrKitは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceIrKitにあります。<br>
<br>
<a href="IRKItAndroid/IrkitImage2.png" target="_blank">
<img src="IRKItAndroid/IrkitImage2.png" border="0"
 width="443" height="274" alt="" /></a>

####<a name="section2.2.2">2.2.2 dConnectDeviceIrKit のBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="IRKItAndroid/IrkitImage3.png" target="_blank">
<img src="IRKItAndroid/IrkitImage3.png" border="0"
 width="304" height="274" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="IRKItAndroid/IrkitImage4.png" target="_blank">
<img src="IRKItAndroid/IrkitImage4.png" border="0"
 width="304" height="274" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="IRKItAndroid/IrkitImage5.png" target="_blank">
<img src="IRKItAndroid/IrkitImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="IRKItAndroid/IrkitImage6.png" target="_blank">
<img src="IRKItAndroid/IrkitImage6.png" border="0"
 width="304" height="274" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectManagerを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="IRKItAndroid/IrkitImage7.png" target="_blank">
<img src="IRKItAndroid/IrkitImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="IRKItAndroid/IrkitImage8.png" target="_blank">
<img src="IRKItAndroid/IrkitImage8.png" border="0"
 width="304" height="274" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="IRKItAndroid/IrkitImage9.png" target="_blank">
<img src="IRKItAndroid/IrkitImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>


## <a name="section3">3. IRKitのAPI Keyの取得方法
IRKitでは、API Keyを取得しなければなりません。<br>
こちらの方法でAPI Keyを取得してください。<br>
[http://getirkit.com/#IRKit-Internet-POST-1-apps](http://getirkit.com/#IRKit-Internet-POST-1-apps)

プロジェクトの/res/values/strings.xmlの以下の要素を取得したAPI Keyで書き換える必要があります。
```
    <!--
    IRKit Parameters.
    IRKitから取得したAPI KEYを記載してください。
     -->
    <string name="apikey">[YOUR API KEY]</string>

```