## 目次
* [1. dConnectManagerのBuildに必要なパッケージ](#section1)
* [2. dConnectManagerのBuild手順](#section2)
    * [2.1. dConnectManagerのImport](#section2.1)
    * [2.2. dConnectManagerのBuild](#section2.2)


## <a name="section1"> 1. dConnectManagerのBuildに必要なパッケージ</a>

dConnectManagerのBuildに必要なパッケージは、以下の通りです。<br>

|プロジェクト|説明|
|:--|:--|
|dConnectServer|Device Connectサーバのインタフェース。|
|dConnectServerNanoHttpd|Device Connectサーバの実装。|
|dConnectLibStreaming|Device Connectのライブストリーミング用ライブラリ。|
|dConnectDemoLib|Device Connectのサンプルアプリ用のライブラリ。|
|dConnectDeviceHost|Hostプラグイン。Managerに同梱されるために必要となる。|

## <a name="section2">2. dConnectManagerのBuild手順</a>

{レポジトリフォルダ}は、GitHubからプロジェクトをチェックアウトしたフォルダを指します。
本書では、androidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。

### <a name="section2.1"> 2.1 dConnectManagerのImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectManagerを選択してください。<br>
dConnectManagerは<br>
{レポジトリフォルダ}/dConnectManager/dConnectManagerにあります。<br>

<center>
    <a href="BuildManualFiles/Manager/ManagerImage01.png" target="_blank">
        <img src="BuildManualFiles/Manager/ManagerImage01.png" border="0" width="443" alt="" />
    </a>
</center>

### <a name="section2.2"> 2.2 dConnectManagerのBuild</a>

下の画像の赤く囲まれたところを押してください。Gradleビルドが始まります。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage02.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage02.png" border="0" width="66" alt="" />
    </a>
</center>
<br>

<center>
    <a href="BuildManualFiles/Manager/ManagerImage02.png" target="_blank">
        <img src="BuildManualFiles/Manager/ManagerImage02.png" border="0" width="316" alt="" />
    </a>
</center>

<br>
インストールするモジュールは以下の通りです。<br>
インストールするモジュールを選択してください。<br>

|モジュール名|説明|
|:--|:--|
|dconnect-manager-app|Android端末向けDeviceConnectManager。|
|dconnect-manager-app-things|AndroidThings向けDeviceConnectManager。|

この状態になったら赤く囲まれているRunボタンを押してください。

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
