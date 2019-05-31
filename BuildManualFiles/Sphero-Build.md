
## 目次
* [1. dConnectDeviceSpheroのBuildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. プロジェクトのImport手順](#section2)
   * [2.1. 外部SDKの設定](#section2.1)
   * [2.2. dConnectDeviceHostのImport](#section2.2)
   * [2.3. dConnectDeviceHostのBuild](#section2.3)


## <a name="section1"> 1. Android SpheroのBuildに必要なパッケージ</a>

Android SpheroプラグインのBuildに必要なパッケージは以下の通りになります。

### <a name="section1.1"> 1.1. Device Connect SDK</a>

|項目|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK。|

### <a name="section1.2"> 1.2. 外部SDK</a>
|項目|説明|
|:--|:--|
|Sphero for Android|Android端末からSpheroにアクセスするためのAPIを提供するSDK。|

## <a name="section2"> 2. プロジェクトのImport手順</a>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。

### <a name="section2.1">2.1. 外部SDKの設定</a>
下記のGitHubのページにて、Android用のSDKをダウンロードしてください。

<a href="https://github.com/orbotix/Sphero-Android-SDK">https://github.com/orbotix/Sphero-Android-SDK</a>

ダウンロード後、PC上の任意の場所に解凍してください。以下、解凍したフォルダのパスを{Sphero SDK}とします。

下記のフォルダにSDKのJARファイルが配置されています。

```
{Sphero SDK}/library/RobotLibrary.jar
```

下記のlibsフォルダを作成し、そこに上記のJARファイルをコピーしてください。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSphero/app/libs
```

下記のフォルダにSDKのsoファイルが配置されています。

```
{Sphero SDK}/library/libs
```

下記のlibsフォルダを作成し、そこに上記のSOファイルをフォルダごとコピーしてください。

```
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSphero/app/src/main/jniLibs
```

以上により、外部SDKへの依存関係が解決されます。


### <a name="section2.2">2.2 dConnectDeviceSpheroのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceSpheroを選択してください。<br>
dConnectDeviceSpheroは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSpheroにあります。

<center>
<a href="BuildManualFiles/SpheroAndroid/SpheroImage01.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.3">2.3 dConnectDeviceSpheroのBuild</a>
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

