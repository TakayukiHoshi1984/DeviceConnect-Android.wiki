各プロジェクトのビルド方法を記載しています。

## 目次

 * [[DeviceConnectManager|DeviceConnectManager-Build]]
 * [[ChromeCast|ChromeCast-Build]]
 * [[FaBo|FaBo-Build]]
 * [[HeartRateDevice|HeartRateDevice-Build]]
 * [[HOGP|HOGP-Build]]
 * [[Hue|Hue-Build]]
 * [[IRKit|IRKit-Build]]
 * [[Linking|Linking-Build]]
 * [[AndroidWear|AndroidWear-Build]]
 * [[Theta|Theta-Build]]
 * [[UVC|UVC-Build]]


## 注意事項

#### 注意1：<br>本Projectの文字コードはUTF-8を使用しています。ビルドエラーが表示される場合は、AndroidStudioの文字コードをUTF-8に設定してください。<br>

<center>
    <a href="BuildManualFiles/Common/utf-8.png" target="_blank">
        <img src="BuildManualFiles/Common/utf-8.png" border="0" width="350" alt="" />
    </a>
</center>

#### 注意2：<br>Windowsでは展開するディレクトリ位置によっては、ファイルパスが長すぎるためにエラーとなりますので、その場合はDeviceConnect-Androidをルートフォルダ(C:¥直下など）に展開してください。<br>
本エラーは、バージョンに関わらず、すべてのWindowsで発生する可能性がありますので、ご注意ください。<br>


#### 注意3:<br>各プラグインをビルドするためには、GitHubアカウントが必要です。
ビルドには、GitHubアカウントとトークンが必要になります。
以下の手順により、プロジェクトでGitHubアカウントとトークンの設定を行ってください。

1. GitHubの[Settings] > [Developer settings] > [Personal access tokens] から作成します。
2. scopeは`repo`、`write:packages`、`read:packages`にチェックを付けて生成してください。
3. プロジェクトのルートディレクトリに`github.properties`というファイルを作成して配置してください。
4. github.propertiesにユーザ名とトークンを入力してください。

```
gpr.usr={ GitHubユーザ名 }
gpr.key={ トークン }
```

以下のように環境変数を設定することで、github.propertiesの追加を省略することができます。

```sh
$ export GPR_USER={ GitHubユーザ名 }
$ export GPR_API_KEY={ トークン }
```