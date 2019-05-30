
## 目次
* [1. dConnectDeviceFaBoのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
   * [2.1. dConnectDeviceFaBoのImport](#section2.1)
   * [2.2. dConnectDeviceFaBoのBuild](#section2.2)
* [3. デバイス(Genuino)との接続](#section3)


## <a name="section1">1. dConnectDeviceFaBoのBuildに必要なパッケージ</a>

dConnectDeviceFaBoプラグインのBuildに必要なパッケージは以下の通りになります。

|プロジェクト|説明|
|:--|:--|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|

## <a name="section2">2. プロジェクトのImport手順</a>
### <a name="section2.1">2.1 dConnectDeviceFaBo のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage01.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage01.png" border="0" width="364" alt="" />
    </a>
</center>

dConnectDeviceFaBoを選択してください。<br>
dConnectDeviceFaBoは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceFaBoにあります。

<center>
<a href="BuildManualFiles/FaBoAndroid/FaBoImage01.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage01.png" border="0" width="443" alt="" />
</a>
</center>

### <a name="section2.2">2.2 dConnectDeviceFaBo のBuild</a>
以下のボタンを押してください。Gradleビルドが始まります。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage02.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage02.png" border="0" width="66" alt="" />
    </a>
</center>
<br>

インストールできるモジュールは以下の通りです。<br>
インストールするモジュールを選択してください。<br>
<br>
<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage15.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage15.png" border="0" width="316" alt="" />
    </a>
</center>
<br>
<br>

|モジュール名|説明|
|:--|:--|
|plugin|Android端末向けFaBo Device Plug-in。|
|things-plugin|AndroidThings向けFaBo Device Plug-in。|

次に、[Edit Configurations...]を押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage15.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage15.png" border="0" width="144" alt="" />
    </a>
</center>

新しくウィンドウが出てきます。まず左側のAndroid App内のappを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage16.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage16.png" border="0" width="364" alt="" />
    </a>
</center>

things-pluginの場合の設定を行う場合も同じように操作してください。<br>

<center>
    <a href="BuildManualFiles/Common/AndroidStudioImage17.png" target="_blank">
        <img src="BuildManualFiles/Common/AndroidStudioImage17.png" border="0" width="364" alt="" />
    </a>
</center>


次に、Runボタンを押してください。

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

## <a name="section3">3. デバイス(Arduino/Genuino)との接続</a>

AndroidデバイスとArduino/GenuinoをUSBで接続します。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage10.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage10.png" border="0" width="500" alt="" />
</a>

Arduinoは、2015年3月にArduino LLC(Ardiono.cc)とArduino SRL(Arduino.org)に内部分裂しています。本プラグインは、Arduino LLC(Ardiono.cc)のArduino/Genuinoに対応しています。Arduino LLC(Ardiono.cc)製のArduino/Genuinoは、米国では商標を保持しているためArduinoという製品名で売られ、米国以外ではGenuinoという製品名で売られています。本プラグインでは、国内で流通するGenuinoをサポートしています。Arduino.org製のArduinoは現時点ではサポートしていません。

対応デバイス

|製品名|説明|
|:--|:--|
|<a href="https://www.arduino.cc/en/Main/ArduinoBoardUno">Genuino Uno</a>|Arduino LLC(Ardiono.cc)製のArduino|
|<a href="https://www.arduino.cc/en/Main/ArduinoBoardUno">Arduino Uno</a>|Arduino LLC(Ardiono.cc)製のArduino|

非対応デバイス

|製品名|説明|
|:--|:--|
|<a href="http://www.arduino.org/products/boards/4-arduino-boards/arduino-uno">Arduino Uno</a>|Arduino SRL(Ardiono.org)製のArduino|

Arduino/Genuinoに<a href="http://www.fabo.io/501.html">FaBo Out/In Shield</a>を装着する事で、<a href="http://wwww.fabo.io">FaBo</a>のモジュール群にアクセスできるようになります。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage11.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage11.png" border="0" width="500" alt="" />
</a>

