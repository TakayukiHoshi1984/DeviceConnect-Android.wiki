

## 目次

* [1. dConnectDevicePebbleのBuildに必要なパッケージ](#section1)<br>
* [2. Pebble SDKのインストール手順](#section2)<br>
* [3. Android プロジェクトのImport手順](#section3)<br>
  * [3.1 Eclipse](#section3.1)<br>
    * [3.1.1. android-support-v7-appcompat のImport](#section3.1.1)<br>
    * [3.1.2. dConnectSDKAndroidのImport](#section3.1.2)<br>
    * [3.1.3. dConnectDevicePluginSDKのImport](#section3.1.3)<br>
    * [3.1.4. Android PebbleプラグインのImport](#section3.1.4)<br>
    * [3.1.5. Android PebbleプラグインのBuild](#section3.1.5)<br>
    * [3.1.6. PebbleAppのImport](#section3.1.6)<br>
  * [3.2 Android Studio](#section3.2)<br>
    * [3.2.1. dConnectDevicePebble のImport](#section3.2.1)<br>
    * [3.2.2. dConnectDevicePebble のBuild](#section3.2.2)<br>
* [4. PebbleAppのビルドと、Android プロジェクトへの登録](#section4)<br>
  * [4.1. Androidの設定](#section4.1)<br>
* [5. 通信プログラム作成時の注意点](#section5)<br>
  * [5.1. 通信プログラム作成上の注意(Android側)](#section5.1)<br>

## <a name="section1">1. dConnectDevicePebbleのBuildに必要なパッケージ<br>
Android PebbleプラグインのBuildに必要なパッケージは以下の通りです。

|プロジェクト|説明|
|:--|:--|
|android-support-v7-appcompat|Android コンパティビリティー|
|dConnectDevicePluginSDK|デバイスプラグイン用のSDK。dConnectSDKAndroidをライブラリとして参照。|
|dConnectSDKAndroid|Androidに関連する部分のSDK|
|dConnectDevicePebble|Android Pebbleプラグイン|
|PebbleApp|Pebble側アプリケーション|

## <a name="section2">2. Pebble SDKのインストール手順<br>
[公式サイト](http://developer.getpebble.com/sdk/)のインストール手順に従ってSDKをインストールします。公式サイトからインストールスクリプトをダウンロードして実行してください。
※ Pebble SDKは、日々開発が進んでいますので、インストールする方法が変わる可能性がありますので、上記の方法でインストールできない場合には[公式サイト](http://developer.getpebble.com/sdk/)をご確認ください。

## <a name="section3">3. Android プロジェクトのBuild手順<br>

{レポジトリフォルダ}は、githubからプロジェクトをチェックアウトしたフォルダを指します。
また、本書ではandroidフォルダにプロジェクトをチェックアウトしたことを前提で説明を行います。
{AndroidSDKのルートフォルダ}はAndroidSDKをインストールしたフォルダであることを前提で説明を行います。
### <a name="section3.1">3.1. Eclipse<br>

#### <a name="section3.1.1">3.1.1 android-support-v7-appcompat のImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="PebbleAndroid/image1.png" target="_blank">
<img src="PebbleAndroid/image1.png" border="0"
 width="364" height="260" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="PebbleAndroid/image2.png" target="_blank">
<img src="PebbleAndroid/image2.png" border="0"
 width="364" height="345" alt="" /></a>

android-support-v7-appcompat を選択し、Finishを押してください。

<a href="PebbleAndroid/image3.png" target="_blank">
<img src="PebbleAndroid/image3.png" border="0"
 width="364" height="362" alt="" /></a>

EclipseのPackage Explorerに、android-support-v7-appcompat が追加されます。

<a href="PebbleAndroid/image4.png" target="_blank">
<img src="PebbleAndroid/image4.png" border="0"
 width="400" height="170" alt="" /></a>

#### <a name="section3.1.2">3.1.2 dConnectSDKAndroid のImport<br>
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="PebbleAndroid/image5.png" target="_blank">
<img src="PebbleAndroid/image5.png" border="0"
 width="360" height="247" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="PebbleAndroid/image6.png" target="_blank">
<img src="PebbleAndroid/image6.png" border="0"
 width="364" height="362" alt="" /></a>

dConnectSDKAndroidを選択し、Finishを押してください。<br>
dConnectSDKAndroidは<br>
{レポジトリフォルダ}/dConnectSDK/dConnectSDKForAndroidにあります。<br>
フォルダ名はdConnectSDKForAndroidとなっている点に注意してください。<br>
<br>
<a href="PebbleAndroid/image7.png" target="_blank">
<img src="PebbleAndroid/image7.png" border="0"
 width="364" height="362" alt="" /></a><br>
<br>
EclipseのPackage Explorerに、dConnectSDKAndroidが追加されます。<br>
<br>
<a href="PebbleAndroid/image8.png" target="_blank">
<img src="PebbleAndroid/image8.png" border="0"
 width="364" height="165" alt="" /></a>

#### <a name="section3.1.3">3.1.3 dConnectDevicePluginSDK のImport

次に、dConnectDevicePluginSDKをImportする。dConnectDevicePluginSDKは、dConnectSDKAndroidをライブラリとして参照します。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="PebbleAndroid/image9.png" target="_blank">
<img src="PebbleAndroid/image9.png" border="0"
 width="364" height="236" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="PebbleAndroid/image10.png" target="_blank">
<img src="PebbleAndroid/image10.png" border="0"
 width="364" height="345" alt="" /></a>

dConnectDevicePluginSDKを選択し、Finishを押してください。

<a href="PebbleAndroid/image11.png" target="_blank">
<img src="PebbleAndroid/image11.png" border="0"
 width="364" height="329" alt="" /></a>

dConnectDevicePluginSDKがImportされます。

<a href="PebbleAndroid/image12.png" target="_blank">
<img src="PebbleAndroid/image12.png" border="0"
 width="364" height="150" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいかを確認してください。

<a href="PebbleAndroid/image13.png" target="_blank">
<img src="PebbleAndroid/image13.png" border="0"
 width="364" height="154" alt="" /></a>

#### エラーが消えない場合の対処方法

dConnectDevicePluginSDKの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択します。

<a href="PebbleAndroid/image14.png" target="_blank">
<img src="PebbleAndroid/image14.png" border="0"
 width="364" height="636" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectSDKAndroid指定フォルダが正しいか確認してください。

<a href="PebbleAndroid/image15.png" target="_blank">
<img src="PebbleAndroid/image15.png" border="0"
 width="364" height="347" alt="" /></a>



#### <a name="section3.1.4">3.1.4 Android Pebbleプラグイン のImport

Android PebbleプラグインをImportします。

Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="PebbleAndroid/image20.png" target="_blank">
<img src="PebbleAndroid/image20.png" border="0"
 width="364" height="246" alt="" /></a>

Android Project from Existing Codeを選択してください。

<a href="PebbleAndroid/image21.png" target="_blank">
<img src="PebbleAndroid/image21.png" border="0"
 width="364" height="345" alt="" /></a>

dConnectDevicePebbleを選択し、Finishを押してください。

<a href="PebbleAndroid/image22.png" target="_blank">
<img src="PebbleAndroid/image22.png" border="0"
 width="364" height="362" alt="" /></a>

dConnectDevicePebbleがImportされるます。

<a href="PebbleAndroid/image23.png" target="_blank">
<img src="PebbleAndroid/image23.png" border="0"
 width="364" height="186" alt="" /></a>

もし、エラーが消えない場合は、dConnectSDKAndroidの参照先が正しいかを確認してください。

#### エラーが消えない場合の対処方法
dConnectDevicePebbleの上で、右クリックを押し、ショートカットメニューを表示し、Propertiesを選択してください。

<a href="PebbleAndroid/image24.png" target="_blank">
<img src="PebbleAndroid/image24.png" border="0"
 width="364" height="594" alt="" /></a>

Androidの項目の、Is Libraryのチェックマークと、参照先のdConnectPluginSDK指定フォルダが正しいか確認してください。

<a href="PebbleAndroid/image25.png" target="_blank">
<img src="PebbleAndroid/image25.png" border="0"
 width="364" height="296" alt="" /></a>

#### <a name="section3.1.5">3.1.5 Android Pebbleプラグイン のBuild
3.1.1〜3.1.4まで全て終えたら下の画像のような状態になっていると思います。
ここで左にあるPackage Explorer内のdConnectManagerを選択し、上の方にあるビルドボタンの横の▼マークを押して、[Run As]-[Android Application]を選択してください。

<a href="PebbleAndroid/image40.png" target="_blank">
<img src="PebbleAndroid/image40.png" border="0"
 width="400" height="258" alt="" /></a>

この画面が出たらChoose a running Android deviceを選択して、インストールしたい端末を選択し、OKをクリックしてください。


#### <a name="section3.1.7">3.1.7 PebbleApp のImport(Pebble側アプリケーション)<br>
最後に、Pebble 側のアプリケーションのプロジェクトをImportします。
Eclipseのメニューから、[File]-[New]-[Project..]を選択してください。

<a href="PebbleAndroid/image26.png" target="_blank">
<img src="PebbleAndroid/image26.png" border="0"
 width="364" height="246" alt="" /></a>

Existing Projects into Workspaceを選択してください。

<a href="PebbleAndroid/image27.png" target="_blank">
<img src="PebbleAndroid/image27.png" border="0"
 width="364" height="361" alt="" /></a>

PebbleAppを選択し、Finishを押してください。

<a href="PebbleAndroid/image28.png" target="_blank">
<img src="PebbleAndroid/image28.png" border="0"
 width="364" height="393" alt="" /></a>

PebbleAppがImportされる。

<a href="PebbleAndroid/image29.png" target="_blank">
<img src="PebbleAndroid/image29.png" border="0"
 width="364" height="236" alt="" /></a>

### <a name="section3.2">3.2 Android Studio<br>
####<a name="section3.2.1">3.2.1 dConnectDevicePebble のImport<br>

まずAndroid Studioを起動してください。<br>

Quick Startの[Open an existing Android Studio project]を選択してください。<br>

<a href="PebbleAndroid/PebbleImage1.png" target="_blank">
<img src="PebbleAndroid/PebbleImage1.png" border="0"
 width="364" height="274" alt="" /></a>

dConnectDevicePebbleを選択してください。

dConnectDevicePebbleは<br>
{レポジトリフォルダ}/dConnectDevicePlugin/dConnectDevicePebbleにあります。<br>
<br>
<a href="PebbleAndroid/PebbleImage2.png" target="_blank">
<img src="PebbleAndroid/PebbleImage2.png" border="0"
 width="443" height="274" alt="" /></a>

####<a name="section3.2.2">3.2.2 dConnectDevicePebble のBuild

Importが終わったら、このようなウィンドウが表示されます。<br>
赤く囲まれたところを押してProjectを選択してください。<br>

<a href="PebbleAndroid/PebbleImage3.png" target="_blank">
<img src="PebbleAndroid/PebbleImage3.png" border="0"
 width="400" height="316" alt="" /></a>

※下の画像の赤く囲まれたところを押してください。ビルドが始まります。<br>

<a href="PebbleAndroid/PebbleImage4.png" target="_blank">
<img src="PebbleAndroid/PebbleImage4.png" border="0"
 width="400" height="316" alt="" /></a>

このような画面が出ますが、OKを押します。<br>

<a href="PebbleAndroid/PebbleImage5.png" target="_blank">
<img src="PebbleAndroid/PebbleImage5.png" border="0"
 width="380" height="93" alt="" /></a>

赤く囲まれたところを押して[Edit Configurations...]を選択してください。<br>

<a href="PebbleAndroid/PebbleImage6.png" target="_blank">
<img src="PebbleAndroid/PebbleImage6.png" border="0"
 width="400" height="316" alt="" /></a>

新しくウィンドウが出てきます。まず左側のAndroid Application内のdConnectDevicePebbleを選択すると右側のような画面が出てきます。
そこで、[Do not launch Activity]を選択してOKを押してください。<br>

<a href="PebbleAndroid/PebbleImage7.png" target="_blank">
<img src="PebbleAndroid/PebbleImage7.png" border="0"
 width="435" height="274" alt="" /></a>

そうするとこの画面に戻ります。<br>
この状態になったら赤く囲まれているRunボタンを押してください。<br>

<a href="PebbleAndroid/PebbleImage8.png" target="_blank">
<img src="PebbleAndroid/PebbleImage8.png" border="0"
 width="400" height="316" alt="" /></a>

その後、このような画面が出てくるので、[Choose a running device]にチェックを入れて、インストールしたい端末を選んでOKをクリックしてください。<br>

<a href="PebbleAndroid/PebbleImage9.png" target="_blank">
<img src="PebbleAndroid/PebbleImage9.png" border="0"
 width="316" height="274" alt="" /></a>

####※注意：setting.gradleファイルはレポジトリ上の構成でビルドできるように設定されているため、ディレクトリ構造を変えてビルドするときはsetting.gradleファイルを適宜書き換えてください。<br>

## <a name="section4">4. PebbleAppのビルドと、Android プロジェクトへの登録<br>

### <a name="section4.1">4.1 dConnectDevicePebbleプロジェクトへの登録
dConnectDevicePebbleと通信するPebbleAppのビルド方法については、[こちら](https://github.com/DeviceConnect/DeviceConnect-Common/wiki/1.1.Pebble#section4.3)を参照してください。

dConnectDevicePebble.pbw をコピーします。
ターミナルから、cp コマンドにてコピーする。以下は cp コマンドの例す。

```
[例] cp PebbleApp/build/dConnectDevicePebble.pbw dConnectDevicePlugin/dConnectDevicePebble/res/raw/dc_pebble.pbw
```

コピー後には、プロジェクトをリフレッシュして、再ビルドしてください。

<a href="PebbleAndroid/image38.png" target="_blank">
<img src="PebbleAndroid/image38.png" border="0"
 width="364" height="370" alt="" /></a>

<a href="PebbleAndroid/image39.png" target="_blank">
<img src="PebbleAndroid/image39.png" border="0"
 width="182" height="310" alt="" /></a>

## <a name="section5">5. 通信プログラム作成時の注意点<br>
### <a name="section5.1">5.1 通信プログラム作成上の注意(Android側)<br>
  PebbleKit.sendDataToPebble(PebbleDictionary data) が送信を完了する前に、PebbleDictionary のインスタンスが消えてしまうと、壊れたデータが送られることになります。その時、Pebble 側は壊れたデータを受信した瞬間にハングアップします。
  対策としては、PebbleKit.sendDataToPebble() の直後で以下のいずれかの処理を入れます。
　・送信後に、ACK/NACK/TIMEOUT を待たせてください
　・2秒程度のSleepを入れてください(非推奨)
　・PebbleDictionary data を永続化させてください(クラス変数化)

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