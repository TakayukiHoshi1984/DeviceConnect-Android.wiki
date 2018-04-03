## 1. 概要
ここでは、Device Connect ManagerのサーバーをHTTPSサーバーとして起動するための手順について説明します。

### 1.1 サーバー証明書
Device Connect Managerのサーバー証明書は自己署名証明書です。よって、Device Connect ManagerのHTTPSサーバーにアクセスする際は、クライアント側の端末にサーバー証明書を「信頼された証明書」としてインストールする必要があります。

以降、Device Connect Managerのサーバー証明書を単に「証明書」と呼びます。

## 2. 設定手順

###  2.1 Android端末のセキュリティ設定
Android OSの仕様上、Android端末にユーザーの手によって証明書をインストールするためには、端末のセキュリティを設定する必要があります。すでに設定済みの場合は、この手順をスキップしてください。


以下、例として Nexus 6P (Android 8.1.0) にPINコードを設定する手順を説明します。

1. 端末の「設定」をタップしてください。
1. 「セキュリティと現在地情報」をタップしてください。
1. 「画面ロック」をタップしてください。
1. 「PIN」をタップしてください。
1. 起動時の保護についての確認が表示されます。「はい」をタップしてください。
1. 設定したいPINを入力し、「次へ」をタップしてください。
1. PINを再入力し、「OK」をタップしてください。
1. 端末がロックされている場合にどこまで通知を表示するかについて任意の項目を選択し、「完了」をタップしてください。

### 2.2 証明書インストール
アクセス元がホスト端末の内部か外部かによって、証明書のインストール手順が異なります。内部・外部の両方からアクセスされる場合は、以下の両方の手順を実行してください。

#### 2.2.1 ホスト端末の内部からアクセスする場合
この場合は、Device Connect Managerの設定画面で「証明書インストール」を選択してください。証明書インストールダイアログが表示されます。

「OK」を押すと、Android端末のシステム側に証明書がインストールされます。

これによって、Android端末の内部 (WebView、または端末にインストールされているWebブラウザ）からDevice Connect ManagerとHTTPS通信ができるようになります。

#### 2.2.2 ホスト端末の外部からアクセスする場合
この場合は、SDカード経由で証明書を取得し、
ここでは、端末の外部とは、Windows または macOS のPCとします。

Device Connect Managerの設定画面で「証明書出力」を選択してください。証明書出力ダイアログが表示されます。SDカード上の出力先のフォルダを入力してください。


デフォルトのフォルダは以下のとおりです。

```
/storage/emulated/0/Android/data/org.deviceconnect.android.manager/files/Documents/
```

「出力」を押すと、SDカード上に keystore.p12 という名前で証明書がコピーされます。

端末とPCをUSBで接続し、以下のadbコマンドで証明書をPC側の任意の場所にコピーしてください。
コピー元のパスはデフォルト設定のものです。

```
$ adb pull /storage/emulated/0/Android/data/org.deviceconnect.android.manager/files/Documents/keystore.p12 ./
```

PC側にコピーしたら、証明書のファイルをPCにインストールしてください。
PCへのインストール手順はOSによって異なります。
OSによって提供されているヘルプ、または以下の外部サイトのページを参考にしてください。

- Windows: [Windows環境で証明書をインポートする方法](https://jp.globalsign.com/support/faq/10.html)
- macOS: [Mac端末での手順](http://www.nu-camcr.org/cert-inst/mac/)

### 2.3 HTTPSサーバー起動
Device Connect Manager の設定画面で「SSL」が ON になっているかどうかを確認してください。

ONになっていた場合、すでに HTTPS サーバーとして起動しています。
OFFになっていた場合は、以下の手順を実行してください。

- Device Connect Managerのサーバーを停止させる。
- 「SSL」をONにする。
- Device Connect Managerのサーバーを再起動させる。

これによって、HTTPS サーバーとして起動します。
