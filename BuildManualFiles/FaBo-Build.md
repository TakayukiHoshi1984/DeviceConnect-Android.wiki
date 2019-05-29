
## 目次
* [1. dConnectDeviceFaBoのBuildに必要なパッケージ](#section1)
* [2. プロジェクトのImport手順](#section2)
   * [2.1. dConnectDeviceFaBoのImport](#section2.1)
   * [2.2. dConnectDeviceFaBoのBuild](#section2.2)
* [3. デバイス(Genuino)との接続](#section3)

#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>
<a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
<img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
</a><br>

#### ※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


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

<a href="BuildManualFiles/FaBoAndroid/FaBoImage1.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage1.png" border="0" width="364" alt="" />
</a>

dConnectDeviceFaBoを選択してください。<br>
dConnectDeviceFaBoは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDeviceFaBoにあります。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage2.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage2.png" border="0" width="443" alt="" />
</a>

### <a name="section2.2">2.2 dConnectDeviceFaBo のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>

<a href="BuildManualFiles/FaBoAndroid/FaBoImage3.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage3.png" border="0" width="304" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage4.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage4.png" border="0" width="304" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage5.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage6.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage6.png" border="0" width="304" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDeviceFaBoを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage7.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage7.png" border="0" width="435"alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage8.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage8.png" border="0" width="304" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/FaBoAndroid/FaBoImage9.png" target="_blank">
<img src="BuildManualFiles/FaBoAndroid/FaBoImage9.png" border="0" width="316" alt="" />
</a>

#### ※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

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

