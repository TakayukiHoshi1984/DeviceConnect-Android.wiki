## 目次

* [1. dConnectDevicePebbleのBuildに必要なパッケージ](#section1)
* [2. Android プロジェクトのImport手順](#section2)
  * [2.1. dConnectDevicePebble のImport](#section2.1)
  * [2.2. dConnectDevicePebble のBuild](#section2.2)
* [3. PebbleAppのビルドとAndroidプロジェクトへの登録](#section3)
  * [3.1. Androidの設定](#section3.1)
* [4. 通信プログラム作成時の注意点](#section4)
  * [4.1. 通信プログラム作成上の注意(Android側)](#section4.1)

#### ※注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。

<div>
    <a href="BuildManualFiles/img_DeviceConnectManager/utf-8.png" target="_blank">
        <img src="BuildManualFiles/img_DeviceConnectManager/utf-8.png" border="0" width="352" alt="" />
    </a>
</div>

####※注意2：<br>Windowsでは展開するディレクトリ位置によっては「パスが長すぎる」とエラーになりますので、その場合はDeviceConnect-Androidをルートフォルダに展開してください。<br>
※本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。
詳しくは<a href="http://windows.microsoft.com/ja-jp/windows/file-names-extensions-faq#1TC=windows-7" target="_blank">こちら</a>をご覧ください。


## <a name="section1">1. dConnectDevicePebbleのBuildに必要なパッケージ</a>
Android PebbleプラグインのBuildに必要なパッケージは以下の通りです。

|プロジェクト|説明|
|:--|:--|
|android-support-v7-appcompat|Android コンパティビリティー|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|
|dConnectDevicePebble|Android Pebbleプラグイン|
|PebbleApp|Pebble側アプリケーション|

## <a name="section2">2. Android プロジェクトのBuild手順</a>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。

### <a name="section2.1">2.1 dConnectDevicePebble のImport</a>

まずAndroid Studioを起動してください。<br>
Quick Startの[Open an existing Android Studio project]を選択してください。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage1.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage1.png" border="0" width="364" alt="" />
</a>

dConnectDevicePebbleを選択してください。<br>
dConnectDevicePebbleは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePebbleにあります。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage2.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage2.png" border="0" width="443" alt="" />
</a>

### <a name="section2.2">2.2 dConnectDevicePebble のBuild</a>

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<

<a href="BuildManualFiles/PebbleAndroid/PebbleImage3.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage3.png" border="0" width="400" alt="" />
</a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage4.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage4.png" border="0" width="400" alt="" />
</a>

このような画面が出ますが、OKを押します。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage5.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage5.png" border="0" width="380" alt="" />
</a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage6.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage6.png" border="0" width="400" alt="" />
</a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDevicePebbleを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage7.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage7.png" border="0" width="435" alt="" />
</a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage8.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage8.png" border="0" width="400" alt="" />
</a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。

<a href="BuildManualFiles/PebbleAndroid/PebbleImage9.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/PebbleImage9.png" border="0" width="316" alt="" />
</a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

## <a name="section3">3. PebbleAppのビルドと、Android プロジェクトへの登録</a>

### <a name="section3.1">3.1 dConnectDevicePebbleプロジェクトへの登録</a>
dConnectDevicePebbleと通信するPebbleAppのビルド方法については、[こちら](https://github.com/DeviceConnect/DeviceConnect-Common/wiki/1.1.Pebble#section4.3)を参照してください。

dConnectDevicePebble.pbw をコピーします。<br>
ターミナルから、cp コマンドにてコピーする。以下は cp コマンドの例す。

```
[例] cp PebbleApp/build/dConnectDevicePebble.pbw dConnectDevicePlugin/dConnectDevicePebble/res/raw/dc_pebble.pbw
```

<a href="BuildManualFiles/PebbleAndroid/image38.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/image38.png" border="0" width="364" alt="" />
</a>

<a href="BuildManualFiles/PebbleAndroid/image39.png" target="_blank">
<img src="BuildManualFiles/PebbleAndroid/image39.png" border="0" width="182" alt="" />
</a>

**pbwファイルは、デバイスプラグインをリリースビルドしないとインストールされませんので、ご注意ください。**

## <a name="section4">4. 通信プログラム作成時の注意点</a>
### <a name="section4.1">4.1 通信プログラム作成上の注意(Android側)</a>

PebbleKit.sendDataToPebble(PebbleDictionary data) が送信を完了する前に、PebbleDictionary のインスタンスが消えてしまうと、壊れたデータが送られることになります。その時、Pebble 側は壊れたデータを受信した瞬間にハングアップします。

対策としては、PebbleKit.sendDataToPebble() の直後で以下のいずれかの処理を入れます。

- 送信後に、ACK/NACK/TIMEOUT を待たせてください
- 2秒程度のSleepを入れてください(非推奨)
- PebbleDictionary data を永続化させてください(クラス変数化)

以下は、Pebble側がハングアップするコードになります。

```java
public void sendWeatherDataToWatch(final Intent response, String dates) {
　 PebbleDictionary data = new PebbleDictionary();
　 data.addInt8(0, (byte) 4);
　 data.addString(1,"");
　 final Timer timer = new Timer();
　 TimerTask task = new TimerTask() {
　　 @Override
　　 public void run() {
　　 PebbleKit.sendDataToPebble(getContext(), _UUID, data);
　　　 //ここで、ACK/NACK/TIMEOUT を待ちます。
　　　 //または、推奨できないが、2秒程度のSleepを入れてください。
　　 }
　 }
　}//送信完了前にこのメソッドからリターンした場合、Pebbleが受信した瞬間にハングアップ
```

Pebble->Android の通信を 0.3秒毎に行っている最中、Android->Pebble の通信は失敗する確率が非常に高いです。このような場合には、Android側からの通信は遠慮がちになるようであるが、Androd->Pebble の送信回数が一定回数を超えると遠慮できずに、送信を行うようです。Android側で送信を、バッファリングするロジックがPebbleSDK 2.4.1 に入った可能性があります。