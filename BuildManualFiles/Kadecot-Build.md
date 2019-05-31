## 目次
* [1. Android KadecotプラグインのBuildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
* [2. プロジェクトのビルド手順](#section2)
   * [2.1. dConnectDeviceKadecotのImport](#section2.1)
   * [2.2. dConnectDeviceKadecotのBuild](#section2.2)

**現在(2019年5月)、Kadecotプロジェクトは終了しているため、このプラグインは動作させることができません。**

## 参考:
* [https://qiita.com/sgrowd/items/d173fefce48b08444835](https://qiita.com/sgrowd/items/d173fefce48b08444835)

## <a name="section1"> 1. Android KadecotプラグインのBuildに必要なパッケージ</a>
Android KadecotプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

## <a name="section2"> 2. プロジェクトのBuild手順</a>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、ここではAndroidフォルダにプロジェクトがチェックアウトされていることを前提で説明を行います。

### <a name="section2.1">2.1. dConnectDeviceKadecotのImport</a>

Android Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceKadecotを選択してください。<br>
dConnectDeviceKadecotは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceKadecotにあります。

<center>
<a href="BuildManualFiles/KadecotAndroid/KadecotImage01.png" target="_blank">
<img src="BuildManualFiles/KadecotAndroid/KadecotImage01.png" border="0" width="443" alt="" />
</a>
</center>

#### <a name="section2.1.2">2.1.2. dConnectDeviceKadecotのBuild</a>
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

