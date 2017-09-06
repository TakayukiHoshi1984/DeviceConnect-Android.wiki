
## 目次
* [1. dConnectDeviceWearのBuildに必要なパッケージ](#section1)
* [2. dConnectDeviceWearのBuild手順](#section2)
 * [2.1 dConnectDeviceWearのImport](#section2.1)
 * [2.2 dConnectDeviceWearのBuild](#section2.2)
* [3 dConnectWearWatchのBuild手順](#section3)
* [4 Wearアプリのインストール](#section4)

#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>
#### ※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。

## <a name="section1"> 1. dConnectDeviceWearのBuildに必要なパッケージ</a>

dConnectDeviceWearのBuildに必要なパッケージは以下の通りになります。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK( Rev 20以降のAndroid Support Libraryのandroid-support-v4.jar が必要)|
|google-play-services_lib|Rev 19以降のGoogle Play Serviceライブラリ|

## <a name="section2"> 2. dConnectDeviceWearのBuild手順</a>
{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。<br>
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。<br>
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。以下の画像では、sdkが{Android SDKのルートフォルダ}にあたります。

### <a name="section2.1">2.1 dConnectDeviceWear のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/WearAndroid/WearImage1.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceWearを選択してください。dConnectDeviceWearは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceWearにあります。

<a href="BuildManualFiles/WearAndroid/WearImage2.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage2.png" border="0" width="443" alt="" />
</a>

### <a name="section2.2">2.2 dConnectDeviceWear のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。

<a href="BuildManualFiles/WearAndroid/WearImage3.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage3.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/WearAndroid/WearImage4.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage4.png" border="0" width="304" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/WearAndroid/WearImage5.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/WearAndroid/WearImage6.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage6.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceWearを選択すると右側のような画面が出てきます。<br>
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/WearAndroid/WearImage7.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage7.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/WearAndroid/WearImage8.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage8.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/WearAndroid/WearImage9.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage9.png" border="0" width="316" alt="" />
</a>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。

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

<a href="BuildManualFiles/WearAndroid/WearImage10.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage10.png" border="0" width="320" alt="" />
</a>

4. GooglePlayアイコンをタップする。

<a href="BuildManualFiles/WearAndroid/WearImage11.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage11.png" border="0" width="320" alt="" />
</a>

5. 同意するをタップする。

<a href="BuildManualFiles/WearAndroid/WearImage12.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage12.png" border="0" width="320" alt="" />
</a>

6. 次に開く画面を下にスクロールするとdConnectDeviceAndroidWearが存在しているので、それをタップする。

<a href="BuildManualFiles/WearAndroid/WearImage13.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage13.png" border="0" width="320" alt="" />
</a>
<a href="BuildManualFiles/WearAndroid/WearImage14.png" target="_blank">
<img src="BuildManualFiles/WearAndroid/WearImage14.png" border="0" width="320" alt="" />
</a><br>

7. インストールが完了するのを待つとDeviceConnectのAPIが使用できるようになる。

