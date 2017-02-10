## 目次
* [1. dConnectIRKitのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
  * [2.1. IRKitのAPI Keyの取得方法](#section2.1)
  * [2.2. dConnectDeviceIrKitのImport](#section2.2)
  * [2.3. dConnectDeviceIrKitのBuild](#section2.3)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。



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

<a href="BuildManualFiles/IRKItAndroid/IrkitImage1.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceIrKitを選択してください。<br>
dConnectDeviceIrKitは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceIrKitにあります。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage2.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage2.png" border="0" width="443" alt="" />
</a>


### <a name="section2.3">2.3 dConnectDeviceIRKit のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage3.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage3.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage4.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage4.png" border="0" width="304" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage5.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage6.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage6.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectManagerを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage7.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage7.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
app/res/values/strings.xmlの[YOUR API KEY]を[2.1. ](#section2.1)で取得したApplication Idに書き換えてください。<br>
書き換えができたら、赤く囲まれているRunボタンを押してください。<br>

<a href="BuildManualFiles/IRKItAndroid/IrkitImage8.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage8.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/IRKItAndroid/IrkitImage9.png" target="_blank">
<img src="BuildManualFiles/IRKItAndroid/IrkitImage9.png" border="0" width="316" alt="" />
</a>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

