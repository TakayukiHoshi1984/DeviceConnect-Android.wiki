## 目次
* [1. dConnectIRKitのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
  * [2.1. IRKitのAPI Keyの取得方法](#section2.1)
  * [2.2. dConnectDeviceIRKitのImport](#section2.2)
  * [2.3. dConnectDeviceIRKitのBuild](#section2.3)


## <a name="section1">1. dConnectIRKitのBuildに必要なパッケージ</a>
dConnectIRKitのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのImport手順</a>

### <a name="section2.1">2.1. IRKitのAPI Keyの取得方法</a>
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

### <a name="section2.2">2.2 dConnectDeviceIRKit のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceIrKitを選択してください。<br>
dConnectDeviceIrKitは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceIRKitにあります。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage2.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage2.png" border="0" width="443" alt="" />
</a>

<center>
<a href="BuildManualFiles/IRKItAndroid/IRKitImage01.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IRKitImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.3">2.3 dConnectDeviceIRKit のBuild</a>
以下のボタンを押してください。Gradleビルドが始まります。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage02.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage02.png" border="0" width="66" alt="" />
    </a>
</center>
<br>

次に、[Edit Configurations...]を押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage06.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage06.png" border="0" width="144" alt="" />
    </a>
</center>

新しくウィンドウが出てきます。まず左側のAndroid App内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage07.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage07.png" border="0" width="364" alt="" />
    </a>
</center>

最後に、Runボタンを押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage03.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage03.png" border="0" width="50" alt="" />
    </a>
</center>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage09.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage09.png" border="0" width="316" alt="" />
    </a>
</center>

**※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。**<br>

