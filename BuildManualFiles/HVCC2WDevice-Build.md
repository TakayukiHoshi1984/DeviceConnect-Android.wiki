## 目次
* [1. Android HVC-C2WプラグインのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのビルド手順](#section2)
     * [2.1. HVC-C2WのAPI KeyとAPP IDの取得方法](#section2.1)
     * [2.2. HVC-C2W用のライブラリの配置](#section2.2)
     * [2.3. dConnectDeviceHVCC2WのImport](#section2.3)
     * [2.4. dConnectDeviceHVCC2WのBuild](#section2.4)

#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>

#### ※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1"> 1. Android HVC-C2WプラグインのBuildに必要なパッケージ</a>
Android HVC-C2WプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|


## <a name="section2"> 2. プロジェクトのBuild手順</a>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
### <a name="section2.1">2.1. HVC-C2WのAPI KeyとAPP IDの取得方法</a>
HVC-C2Wでは、API KeyとAPP IDを取得しなければなりません。<br>
こちらから開発者登録し、API KeyとAPP IDを取得してください。<br>
[Sensing Egg Project](https://plus-sensing.omron.co.jp/member/index.php?toid=PC_LOGIN&fromid=PC_LOGIN)

プロジェクトの/res/values/strings.xmlの以下の要素を取得したAPI KeyとAPP IDで書き換える必要があります。

```xml
    <string name="api_key">[YOUR API KEY]</string>
    <string name="app_id">[YOUR APP ID]</string>
```

### <a name="section2.2">2.2. HVC-C2W用のライブラリの配置</a>
HVC-C2Wのサンプルアプリは、GitHubの以下のサイトで公開されています。
[Sensing Egg Project GitHub](https://plus-sensing.omron.co.jp/product/sdk/)

* HVCW.jar
以下のディレクトリに配置してください。
```
/DeviceConnect-Android/dConnectDevicePlugin/dConnectDeviceHVCC2W/app/libs
```

* SOファイル

[HVC_C2W_SDK_Android/libs/](https://github.com/OmronSensingEggProject/HVC_C2W_SDK_Android/tree/master/libs)の/armeabi-v7aと/x86をディレクトリごと以下のディレクトリに配置してください。

```
/DeviceConnect-Android/dConnectDevicePlugin/dConnectDeviceHVCC2W/app/src/main/jniLibs
```

**HVC_C2W_SDK_Android/libs/のlibHVCW.soにはjni部分が入っていないため、このままではデバイスプラグインインストール時にエラーが起きてしまいます。そのため、libHVCW.soのみは、[こちら](https://github.com/OmronSensingEggProject/HVC_C2W_SDK_Android/tree/master/sample/demo/hvc_c2w_sample/app/src/main/jniLibs)のディレクトリに配置されているものを使用してください。**


### <a name="section2.3">2.3 dConnectDeviceHVCC2WのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot001.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot001.png" border="0" width="364" alt="" />
</a>

dConnectDeviceHVCC2Wを選択してください。<br>
dConnectDeviceHVCC2Wは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHVCC2Wにあります。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot002.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot002.png" border="0" width="443" alt="" />
</a>

### <a name="section2.4">2.4 dConnectDeviceHVCC2WのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot003.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot003.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot004a.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot004a.png" border="0" width="400" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot005.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot005.png" border="0" width="400" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot004b.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot004b.png" border="0" width="400" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceHVCC2Wを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="BuildManualFiles/HVCC2WAndroid/screenshot006.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot006.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot004c.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot004c.png" border="0" width="400" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/HVCC2WAndroid/screenshot007.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/screenshot007.png" border="0" width="316" alt="" />
</a>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

#### ※注意：このデバイスプラグインでは、Bluetooth Low Energyを使用しているために、AndroidOS 4.3以前のデバイスでは動作しません。