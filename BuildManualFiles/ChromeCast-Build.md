## 目次
* [1. dConnectChromeCastのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのBuild手順](#section2)
     * [2.1. Application IDの取得方法](#section2.1)
     * [2.2. dConnectDeviceChromeCast のImport](#section2.3)
     * [2.3. dConnectDeviceChromeCast のBuild](#section2.4)

## <a name="section1">1. dConnectChromeCastのBuildに必要なパッケージ</a>

dConnectChromeCastのBuildに必要なパッケージは以下の通りになります。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. dConnectDeviceChromeCastのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。


### <a name="section2.1">2.1. Application IDの取得方法</a>
ChromeCastを使用する場合は、Application IDを以下のサイトの手順により取得しなければいけません。
https://developers.google.com/cast/docs/registration

取得したApplication IDをChromeCastデバイスプラグインのプロジェクトのres/values/strings.xml
の中のapplication_idに書き換えてください。

```xml
   	<string name="application_id">[YOUR APPLICATION ID]</string>
```

Application IDが開発者用の場合は、ChromeCastに刻印されたIDをConsole画面に登録する必要があるので注意してください。

### <a name="section2.2">2.2 dConnectDeviceChromeCastのImport</a>

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceChromeCastを選択してください。<br>
dConnectDeviceChromeCastは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceChromeCastにあります。<br>

<a href="BuildManualFiles/ChromeCastAndroid/ChromeCastImage01.png" target="_blank">
<img src="BuildManualFiles/ChromeCastAndroid/ChromeCastImage01.png" border="0" width="443" alt="" />
</a>

### <a name="section2.3">2.3 dConnectDeviceChromeCastのBuild</a>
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

app/res/values/strings.xmlの[YOUR APPLICATION ID]を[2.1.](#section2.1)で取得したApplication Idに書き換えてください。<br>
書き換えができたら、Runボタンを押してください。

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

