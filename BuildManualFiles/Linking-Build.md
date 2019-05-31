## 目次
* [1. Android LinkingプラグインのBuildに必要なパッケージ](#section1)<br>
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部 SDK](#section1.2)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. 外部SDKの設定](#section2.1)
      * [2.1.1. Linking SDK](#section2.1.1)
   * [2.2. Android Studio](#section2.2)
     * [2.2.1. dConnectDeviceLinkingのImport](#section2.2.1)
     * [2.2.2. dConnectDeviceLinkingのBuild](#section2.2.2)


## <a name="section1"> 1. Android LinkingプラグインのBuildに必要なパッケージ</a><br>
Android LinkingプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a><br>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 外部 SDK</a><br>

|項目|説明|
|:--|:--|
|LinkingSDK|Linking用のSDK。LinkingアプリとのIntent処理などをラップ。|

## <a name="section2"> 2. プロジェクトのBuild手順</a><br>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではAndroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>

### <a name="section2.1">2.1. 外部SDKの設定</a>
#### <a name="section2.1.1">2.1.1. Linking SDK</a>
下記のページにて、所定の手順に従い、Android用のSDK ver 2.0.0をダウンロードしてください。

<a href="https://linkingiot.com/developer/">https://linkingiot.com/developer/</a>

ダウンロード後、PC上の任意の場所に解凍してください。以下、解凍したフォルダのパスを{Linking SDK}とします。

現在の最新版 (v2.0.0) では、下記のフォルダにSDKのJARファイルが配置されています。

```
{Linking SDK}/sdaiflib.jar
```

下記のlibsフォルダを作成し、そこに上記のJARファイルをコピーしてください。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceLinking/app/libs
```

以上により、外部SDKへの依存関係が解決されます。

### <a name="section2.2">2.2. Android Studio</a>
#### <a name="section2.2.1">2.2.1. dConnectDeviceLinkingのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceLinkingを選択してください。<br>
dConnectDeviceLinkingは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceLinkingにあります。<br>
<br>
<a href="BuildManualFiles/LinkingAndroid/LinkingImage002.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage002.png" border="0"
 width="443" alt="" /></a>

<center>
<a href="BuildManualFiles/LinkingAndroid/LinkingImage01.png" target="_blank">
<img src="BuildManualFiles/LinkingAndroid/LinkingImage01.png" border="0" width="443" alt="" />
</a>
</center>


#### <a name="section2.2.2">2.2.2. dConnectDeviceLinkingのBuild</a>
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
<br><br>
**※注意：このデバイスプラグインでは、Bluetooth Low Energyを使用しているために、AndroidOS 4.3以前のデバイスでは動作しません。**
