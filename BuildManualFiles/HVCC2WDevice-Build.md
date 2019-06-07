## 目次
* [1. Android HVC-C2WプラグインのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのビルド手順](#section2)
     * [2.1. HVC-C2WのAPI KeyとAPP IDの取得方法](#section2.1)
     * [2.2. HVC-C2W用のライブラリの配置](#section2.2)
     * [2.3. dConnectDeviceHVCC2WのImport](#section2.3)
     * [2.4. dConnectDeviceHVCC2WのBuild](#section2.4)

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
[Sensing Egg Project](https://plus-sensing.omron.co.jp/member/index.php?toid=PC_LOGIN&fromid=PC_LOGIN)<br><br>

**現在、2019年5月末をもってAPIキーの発行が停止しているため、新規に使えない可能性があります。**<br>
[HVC-C2Wサポート情報](https://plus-sensing.omron.co.jp/news/201904_hvc-support/)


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

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceHVCC2Wを選択してください。<br>
dConnectDeviceHVCC2Wは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceHVCC2Wにあります。

<center>
<a href="BuildManualFiles/HVCC2WAndroid/HVCC2WImage01.png" target="_blank">
<img src="BuildManualFiles/HVCC2WAndroid/HVCC2WImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.4">2.4 dConnectDeviceHVCC2WのBuild</a>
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

