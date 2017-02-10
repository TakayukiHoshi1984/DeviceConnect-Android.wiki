
## 目次
* [1. dConnectDeviceSpheroのBuildに必要なパッケージ](#section1)
   * [1.1. Device Connect SDK](#section1.1)
   * [1.2. 外部SDK](#section1.2)
* [2. プロジェクトのImport手順](#section2)
   * [2.1. 外部SDKの設定](#section2.1)
   * [2.2. dConnectDeviceHostのImport](#section2.2)
   * [2.3. dConnectDeviceHostのBuild](#section2.3)

####※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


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

<a href="BuildManualFiles/SpheroAndroid/SpheroImage1.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceSpheroを選択してください。<br>
dConnectDeviceSpheroは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceSpheroにあります。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage2.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage2.png" border="0" width="443" alt="" />
</a>

### <a name="section2.3">2.3 dConnectDeviceSpheroのBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage3.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage3.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage4.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage4.png" border="0" width="304 alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage5.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage6.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage6.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceSpheroを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage7.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage7.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage8.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage8.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/SpheroAndroid/SpheroImage9.png" target="_blank">
<img src="BuildManualFiles/SpheroAndroid/SpheroImage9.png" border="0" width="316" alt="" />
</a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>