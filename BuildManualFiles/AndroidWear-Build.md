
## 目次
* [1. dConnectDeviceWearのBuildに必要なパッケージ](#section1)
* [2. dConnectDeviceWearのBuild手順](#section2)
 * [2.1 dConnectDeviceWearのImport](#section2.1)
 * [2.2 dConnectDeviceWearのBuild](#section2.2)
* [3 dConnectWearWatchのBuild手順](#section3)
* [4 Wearアプリのインストール](#section4)


## <a name="section1"> 1. dConnectDeviceWearのBuildに必要なパッケージ</a>

dConnectDeviceWearのBuildに必要なパッケージは以下の通りになります。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

## <a name="section2"> 2. dConnectDeviceWearのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。

### <a name="section2.1">2.1 dConnectDeviceWear のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceWearを選択してください。dConnectDeviceWearは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceWearにあります。

<center>
<a href="BuildManualFiles/WearAndroid/AndroidWearImage01.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/AndroidWearImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.2">2.2 dConnectDeviceWear のBuild</a>
以下のボタンを押してください。Gradleビルドが始まります。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage02.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage02.png" border="0" width="66" alt="" />
    </a>
</center>
<br>

次に、[Edit Configurations...]を押してください。

<center>
    <a href="BuildManualFiles/WearAndroid/AndroidWearImage02.png" target="_blank">
        <img src="BuildManualFiles/WearAndroid/AndroidWearImage02.png" border="0" width="144" alt="" />
    </a>
</center>

新しくウィンドウが出てきます。まず左側のAndroid App内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<center>
    <a href="BuildManualFiles/WearAndroid/AndroidWearImage03.png" target="_blank">
        <img src="BuildManualFiles/WearAndroid/AndroidWearImage03.png" border="0" width="364" alt="" />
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



## <a name="section3">3 dConnectWearWatchのBuild手順</a>
 dConnectDeviceWearは、AndroidWearを操作するためのアプリとしてdConnectWearWatchというアプリをビルドし、AndroidWearにインストールする必要があります。

dConnectWearWatchのBuild手順については、[こちら](https://github.com/DeviceConnect/DeviceConnect-Common/wiki/1.2.AndroidWear)を参照してください。

<b>Android側とAndroidWear側のアプリは、それぞれ同じ証明書を使ったものでしか通信を行うことができないため、注意してください。</b>


## <a name="section4">4 Wearアプリのインストール</a>
 AndroidWear2.0.0から、AndroidWear側でのアプリのインストール方法が変わりました。<br>
 そのため、スマートフォンとAndroidWearの接続とdConnectDeviceAndroidWearのインストールが完了後に以下の手順を行う必要があります。<br>
<br>
1. AndroidWearとAndroid端末の接続処理を行う。
2. Android端末側にdConnectDeviceAndroidWearをインストールする。
3. AndroidWear側のアプリ一覧画面を開く。

<a href="BuildManualFiles/WearAndroid/AndroidWearImage05.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/AndroidWearImage05.png" border="0" width="320" alt="" />
</a>

4. GooglePlayアイコンをタップする。

<a href="BuildManualFiles/WearAndroid/AndroidWearImage06.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/AndroidWearImage06.png" border="0" width="320" alt="" />
</a>

5. 同意するをタップする。

<a href="BuildManualFiles/WearAndroid/AndroidWearImage07.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/AndroidWearImage07.png" border="0" width="320" alt="" />
</a>

6. 次に開く画面を下にスクロールするとdConnectDeviceAndroidWearが存在しているので、それをタップする。

<a href="BuildManualFiles/WearAndroid/AndroidWearImage08.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/AndroidWearImage08.png" border="0" width="320" alt="" />
</a>
<a href="BuildManualFiles/WearAndroid/AndroidWearImage09.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/AndroidWearImage09.png" border="0" width="320" alt="" />
</a><br>

7. インストールが完了するのを待つとDeviceConnectのAPIが使用できるようになる。
