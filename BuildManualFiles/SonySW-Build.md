## 目次

* [1. dConnectDeviceSonySWのBuildに必要なパッケージ](#section1)<br>
* [2. dConnectDeviceSonySWのBuild手順](#section2)<br>
 * [2.1. dConnectSDKAndroidのImport](#section2.1)<br>
 * [2.2. dConnectDevicePluginSDKのImport](#section2.2)<br>
 * [2.3. SmartExtentionSDKのImport](#section2.3)<br>
 * [2.4. dConnectDeviceSonySWのImport](#section2.4)<br>
 * [2.5. dConnectDeviceSonySWのBuild](#section2.5)<br>

## <a name="section1"> 1. dConnectDeviceSonySWのBuildに必要なパッケージ<br>

dConnectDeviceSonySWプラグインのBuildに必要なパッケージは以下の通りです。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectSDKAndroid|Androidに関連する部分のSDK|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。<br>上記のdConnectSDKAndroidをAndroidライブラリとして参照。|
|SmartExtentionAPI|Sony社製 Sony Add-on SDKに内包|
|SmartExtentionUtils|Sony社製 Sony Add-on SDKに内包|

## <a name="section2">2. dConnectDeviceSonySWのBuild手順<br>
dConnectDeviceSonySWのBuildは下記の手順で行います。<br>
※dConnectDeviceSonySWプラグインはAndroid Studioに対応していません。

#### <a name="section2.1"> 2.1 dConnectSDKAndroidのImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="SonySWAndroid/image1.png" target="_blank">
<img src="SonySWAndroid/image1.png" border="0"
 width="475" height="330" alt="" /></a>

Android Project from Existing Codeを選択してください。<br>

<a href="SonySWAndroid/image2.png" target="_blank">
<img src="SonySWAndroid/image2.png" border="0"
 width="450" height="394" alt="" /></a>

dConnectSDKAndroidを選択し、Finishを押します。<br>
※ディレクトリ名はdConnectSDKForAndroidとなっている点に注意してください。<br>
dConnectSDKForAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
<br>
<a href="HostAndroid/dConnectSDKForAndroid.png" target="_blank">
<img src="HostAndroid/dConnectSDKForAndroid.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="SonySWAndroid/image3.png" target="_blank">
<img src="SonySWAndroid/image3.png" border="0"
 width="420" height="374" alt="" /></a>

EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。<br>

<a href="SonySWAndroid/image4.png" target="_blank">
<img src="SonySWAndroid/image4.png" border="0"
 width="400" height="200" alt="" /></a>

#### <a name="section2.2">2.2 dConnectDevicePluginSDKのImport<br>

次に、dConnectDevicePluginSDKをImportします。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。<br>

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>

<a href="SonySWAndroid/image5.png" target="_blank">
<img src="SonySWAndroid/image5.png" border="0"
 width="400" height="274" alt="" /></a>

Android Project from Existing Codeを選択してください。<br>

<a href="SonySWAndroid/image6.png" target="_blank">
<img src="SonySWAndroid/image6.png" border="0"
 width="450" height="384" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押します。<br>

※dConnectDevicePluginSDKは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePluginSDKにあります。<br>
※下の画像では/androidが{レポジトリフォルダ}にあたります。<br>
<br>
<a href="HostAndroid/dConnectDevicePluginSDK.png" target="_blank">
<img src="HostAndroid/dConnectDevicePluginSDK.png" border="0"
 width="400" height="263" alt="" /></a><br>
<a href="SonySWAndroid/image7.png" target="_blank">
<img src="SonySWAndroid/image7.png" border="0"
 width="450" height="374" alt="" /></a><br>

dConnectDevicePluginSDKがImportされます。<br>

<a href="SonySWAndroid/image8.png" target="_blank">
<img src="SonySWAndroid/image8.png" border="0"
 width="250" height="104" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいか確認してください。<br>

<a href="SonySWAndroid/image9.png" target="_blank">
<img src="SonySWAndroid/image9.png" border="0"
 width="250" height="104" alt="" /></a>

#### エラーが消えない場合の対処方法
dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。<br>

<a href="SonySWAndroid/image10.png" target="_blank">
<img src="SonySWAndroid/image10.png" border="0"
 width="250" height="454" alt="" /></a>


Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroidの指定フォルダが正しいか確認してください。<br>

<a href="SonySWAndroid/image11.png" target="_blank">
<img src="SonySWAndroid/image11.png" border="0"
 width="420" height="374" alt="" /></a>

#### <a name="section2.3">2.3 SmartExtensionSDKのImport
以下のURLに従い、SDK Managerを使用してSmartExtensionSDKをサポートライブラリとして入手してください。<br>
http://developer.sonymobile.com/downloads/tool/smart-extension-sdk/

<a href="SonySWAndroid/image12.png" target="_blank">
<img src="SonySWAndroid/image12.png" border="0"
 width="400" height="274" alt="" /></a>

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。<br>
Android Project from Existing Codeを選択してください。<br>

※SmartExtensionAPIとSmartExtensionUtilsは<br>
{Android SDKのルートフォルダ}/add-ons/addon-sony_add-on_sdk_{VERSION}-sony-19/samples/SmartExtensions/<br>
にあります。<br>
※{VERSION}には、Sony Add-on SDKのバージョンが入ります。<br>
※下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。<br>
※SonySWデバイスプラグインは、VERSION3.0で動作確認をしています。<br>
<br>
<a href="SonySWAndroid/image13.png" target="_blank">
<img src="SonySWAndroid/image13.png" border="0"
 width="470" height="110" alt="" /></a>

SmartExtensionAPIとSmartExtensionUtilsを選択し、Finishを押します。<br>

<a href="SonySWAndroid/image14.png" target="_blank">
<img src="SonySWAndroid/image14.png" border="0"
 width="500" height="450" alt="" /></a>

SmartExtensionAPIとSmartExtensionUtilsがImportされます。<br>

<a href="SonySWAndroid/image15.png" target="_blank">
<img src="SonySWAndroid/image15.png" border="0"
 width="280" height="180" alt="" /></a>

####<a name="section2.4"> 2.4 dConnectDeviceSonySWプラグインのImport<br>

最後にdConnectDeviceSonySWプラグインをImportします。<br>

Eclipseのメニューから、[File]-[New]-[Project..]を選択します。<br>

<a href="SonySWAndroid/image16.png" target="_blank">
<img src="SonySWAndroid/image16.png" border="0"
 width="400" height="274" alt="" /></a>

Android Project from Existing Codeを選択します。<br>

<a href="SonySWAndroid/image17png" target="_blank">
<img src="SonySWAndroid/image17.png" border="0"
 width="400" height="374" alt="" /></a>

dConnectDeviceSWを選択し、Finishを押します。<br>

<a href="SonySWAndroid/image18.png" target="_blank">
<img src="SonySWAndroid/image18.png" border="0"
 width="400" height="374" alt="" /></a>

dConnectDeviceSWがImportされます。<br>

<a href="SonySWAndroid/image19.png" target="_blank">
<img src="SonySWAndroid/image19.png" border="0"
 width="200" height="164" alt="" /></a>

もし、エラーが消えない場合は、dConnectDevicePluginSDKの参照先と<br>
SmartExtensionAPI, SmartExtensionUtilsの参照先が正しいか確認してください。<br>

<a href="SonySWAndroid/image20.png" target="_blank">
<img src="SonySWAndroid/image20.png" border="0"
 width="400" height="374" alt="" /></a>

#### エラーが消えない場合の対処方法<br>

dConnectDeviceSWの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="SonySWAndroid/image21.png" target="_blank">
<img src="SonySWAndroid/image21.png" border="0"
 width="360" height="524" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectDevicePluginSDKの指定フォルダが正しいか確認してください。<br>

#### <a name="section2.5"> 2.5 dConnectDeviceSonySWのBuild<br>

2.1〜2.4まで全て終えたら下の画像のような状態になります。<br>

<a href="SonySWAndroid/image22.png" target="_blank">
<img src="SonySWAndroid/image22.png" border="0"
 width="380" height="200" alt="" /></a>

ここで左にあるPackage Explorer内のdConnectDeviceSonySWを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。<br>

<a href="SonySWAndroid/image23.png" target="_blank">
<img src="SonySWAndroid/image23.png" border="0"
 width="460" height="324" alt="" /></a>

この画面が出たらChoose a running Android devivceを選択して、インストールしたい端末を選択し、OKをクリックしてください。<br>

