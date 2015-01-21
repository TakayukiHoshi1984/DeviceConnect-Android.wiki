

## 目次
1. はじめに	
2. Device Connect について	
	1. Device Connect対応のProfile
	2. Device Connectへの接続
	3. サンプルの作成
	4. MainActivityの編集
3. SDKを用いたAndroidアプリケーションの開発
	1. AccessTokenをDevice Connectから取得
		1. dConnectSDKAndroidのインポート
		2. dConnectSDKAndroidライブラリプロジェクトの追加
		3. AccessToken取得部の実装
	2. NetworkServiceDiscoveryの実装
	3. デバイスプラグインのRESTfulでの問い合わせ処理実装



## 1. はじめに

本ドキュメントは、Device Connect API 1.0を用いてAndroid アプリケーションを開発する手法について解説する。Androidに関する一般的な知識と、Javaに関する一般的な知識を保持している事を提に解説していく。



## 2. Device Connect について

Device Connectでは、RESTfulのやり取りで、命令やデータの送受信が可能である。各処理は、Profileという形でURIが割り振られ、そのURIをJavaScriptで呼び出す事で、処理を行う。

### 2.1. Device Connect対応のProfile

Device Connectで、サポートしている標準Profileを以下に示す。

|||
|:---|:---|
|System API|Device Connect本体の情報や、プラグインの情報、プラグインの設定画面の起動などができる。|
|Battery Status API|バッテリーの状態を保持できる。|
|Proximity API|デバイスと物体との近接状態を取得する。|
|Media Player API|メディアの再生(音声, 音楽, 動画)を行う。|
|Network Service Discovery API|デバイスの対応Profile一覧を取得する。|
|Vibration API|デバイスをバイブレートする命令を送る。|
|Notification API|デバイスに通知(Notification)を行う。|
|Setting API|デバイスの設定(音量, 画面輝度, 画面スリープ時間等)を行う。|
|DeviceOrientation API|デバイスの加速度等を取得する。|
|File API|デバイスとFileの送信、受信等を行う。|
|File Descriptor API|デバイスにFileの生成、書き込み/読み込み等を行う。|
|MediaStream Recording API|メディアの録音(音声,音楽,動画)を行う。|
|Phone API|デバイスに電話発信の命令を送る。|

### 2.2. Device Connectへの接続

Device Connectでは、Androidで開発されるアプリケーションは、スマートデバイス内のローカルに起動しているhttpdサーバに問い合わせを行う事で、ハードウェアの操作や、情報取得を行う事が可能である。

![image1.png](DeviceConnectApplicationManual/image1.png)
図1. Device Connect Managerへの問い合わせ



### 2.3 サンプルの作成 
Androidアプリケーションにて、Device Connect Managerに問い合わせを行い、結果のJSONを取得するサンプルを作成しながら解説をする。

Eclipseの[File]-[New]-[Android Application Project]を選択する。

![image2.png](DeviceConnectApplicationManual/image2.png)

Application Name, Project Name, Package Nameを入力する。

|||
|:---|:---|
|Application Name|AndroidAppSample|
|Project Name|AndroidAppSample|
|Package Name|com.example.androidappsample|
|Minimum Required SDK|Android 4.0|

![image3.png](DeviceConnectApplicationManual/image3.png)

![image4.png](DeviceConnectApplicationManual/image4.png)

アイコンを選択する。

![image5.png](DeviceConnectApplicationManual/image5.png)

![image6.png](DeviceConnectApplicationManual/image6.png)

Activityを選択する。

![image7.png](DeviceConnectApplicationManual/image7.png)

Activity名を入力する。

![image8.png](DeviceConnectApplicationManual/image8.png)

ここまでAndroid Application Wizardに従ってプロジェクトを作成すると、以下のようにPackage Explorerにプロジェクトが追加される。

![image9.png](DeviceConnectApplicationManual/image9.png)


### 2.4MainActivityの編集

表示画面となる res/layout/main_activity.xmlと、MainActivity.javaを編集する。


```res/layout/main_activity.xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="${relativePackage}.${activityClass}" >

    <Button android:id="@+id/button"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="Button" />

</RelativeLayout>
```


```MainActivity.java
package com.example.androidappsample;

import org.apache.http.HttpResponse;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.impl.client.DefaultHttpClient;
import org.apache.http.util.EntityUtils;

import android.app.Activity;
import android.content.Context;
import android.os.Bundle;
import android.os.Looper;
import android.view.View;
import android.view.View.OnClickListener;
import android.widget.Button;
import android.widget.Toast;

public class MainActivity extends Activity implements OnClickListener {

	private Button mButton;
	private Context mContext;

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
		mContext = this.getBaseContext();

		mButton = (Button) findViewById(R.id.button);
		mButton.setOnClickListener(this);
	}

	@Override
	public void onClick(View v) {
		(new Thread(new Runnable() {
			@Override
			public void run() {
				try {
					String url = "http://localhost:4035/gotapi/system";
					HttpGet mMethod = new HttpGet(url);
					DefaultHttpClient mClient = new DefaultHttpClient();
					HttpResponse response = mClient.execute(mMethod);

					String mResult = EntityUtils.toString(response.getEntity(),
							"UTF-8");

					Looper.prepare();
					Toast.makeText(mContext, mResult, Toast.LENGTH_LONG).show();
					Looper.loop();

				} catch (Exception e) {
					e.printStackTrace();
				}
			}
		})).start();
	}
}
```

http通信を行うため、AndroidManifest.xmlに、INTERNETのPermissionを設定する。

```AndroidManifest.xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.androidappsample"
    android:versionCode="1"
    android:versionName="1.0" >

    <uses-sdk
        android:minSdkVersion="14"
        android:targetSdkVersion="21" />
    <uses-permission android:name="android.permission.INTERNET"/>

    <application
        android:allowBackup="true"
        android:icon="@drawable/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
        <activity
            android:name=".MainActivity"
            android:label="@string/app_name" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

ここまでの作成を終えた後、このサンプルをインストールして起動すると、以下のような画面が表示される。

![image10.png](DeviceConnectApplicationManual/image10.png)



Buttonを押す事で、端末にインストールされているDevice Connect 1.0 デバイスプラグインの情報を取得して、Toastで表示する事が出来る。

![image11.png](DeviceConnectApplicationManual/image11.png)


## 3. SDKを用いたAndroidアプリケーションの開発
Device Connectとの通信には、いくつかの手順を行う必要がある。Androidでアプリケーションを開発する際に、最初にAccessTokenを取得する。また、接続したハードウェアのDeviceIdをNetwork Service Discovery Profileにアクセスして取得する。AccessTokenとDeviceIdを用いて、操作したいハードウェアのプラグインに対して処理の送信が可能となる。

![image12.png](DeviceConnectApplicationManual/image12.png)


### 3.1. AccessTokenをDevice Connectから取得
Device Connectにアクセスするアプリは、OAuth(Local)認証で用いるAccessTokenを、Device Connect Managerより発行してもらう必要がある。本サンプルから、Device Connect SDK Android版を用いて解説する。

#### 3.1.1. dConnectSDKAndroidのインポート
Eclipseのimport機能で、プロジェクト「dConnectSDKAndroid」をインポートする。
Eclipseのメニューから[File]-[New]-[Project..]を選択する。

![image13.png](DeviceConnectApplicationManual/image13.png)

Androidの下にあるAndroid Project from Existing Codeを選択する。

![image14.png](DeviceConnectApplicationManual/image14.png)

Browse...ボタンを押下して、dConnectSDKAndroidを選択すると、Project to importにdConnectSDKAndroidが表示されるので、チェックボックスにチェックをしてFinishボタンを押下する。

![image15.png](DeviceConnectApplicationManual/image15.png)


これで、dConnetSDKAndroidがEclipseのプロジェクトとしてインポートされる。
正常にインポートされた場合に以下のようなAndroidライブラリプロジェクトがPackage Explorerに追加される。

![image16.png](DeviceConnectApplicationManual/image16.png)

#### 3.1.2. dConnectSDKAndroidライブラリプロジェクトの追加

インポートしたdConnectSDKAndroidライブラリをAndroidAppSampleで使用できるように設定を行う。
Package ExplorerでAndroidAppSampleのプロパティを開き、左の項目からAndroidを選択し、右下の参照ライブラリ一覧の脇にあるAddボタンを押下してdConnectSDKAndroidを追加する。

![image17.png](DeviceConnectApplicationManual/image17.png)


プロジェクトによっては、android-support-v4.jarで警告が発生する場合がある。その際には、android-support-v4.jarを削除する*1。

*1: オフィシャルAndroid SDKによって提供されるSupport Libraryは随時アップデートされるため、様々なバージョンが存在する。Device Connectのプロジェクト群の内にバージョンの異なるSupport Libraryが共存してしまう際は、バージョン競合によってプロジェクトのビルドが失敗するので、いずれか1つのバージョンのSupport Libraryのみ残す様に、参照ライブラリを含めプロジェクトで使われるSupport Libraryを整理する必要ある。


#### 3.1.3. AccessToken取得部の実装
画面にボタンを追加して、ボタン押下でAccessToken取得処理を行わせるように実装する。

```res/layout/main_activity.xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="${relativePackage}.${activityClass}" >

    <Button android:id="@+id/button1"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="System" />

    <Button android:id="@+id/button2"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentLeft="true"
        android:layout_below="@+id/button1"
        android:text="Get AccessToken" />

</RelativeLayout>
```


```MainActivity.java
package com.example.androidappsample;

import org.apache.http.HttpResponse; 
import org.apache.http.client.methods.HttpGet; 
import org.apache.http.impl.client.DefaultHttpClient; 
import org.apache.http.util.EntityUtils; 

import com.nttdocomo.dconnect.message.DConnectMessage.ErrorCode;
import com.nttdocomo.dconnect.profile.AuthorizationProfileConstants;
import com.nttdocomo.dconnect.profile.BatteryProfileConstants;
import com.nttdocomo.dconnect.profile.ConnectProfileConstants;
import com.nttdocomo.dconnect.profile.DeviceOrientationProfileConstants;
import com.nttdocomo.dconnect.profile.FileDescriptorProfileConstants;
import com.nttdocomo.dconnect.profile.FileProfileConstants;
import com.nttdocomo.dconnect.profile.MediaPlayerProfileConstants;
import com.nttdocomo.dconnect.profile.MediaStreamRecordingProfileConstants;
import com.nttdocomo.dconnect.profile.NetworkServiceDiscoveryProfileConstants;
import com.nttdocomo.dconnect.profile.NotificationProfileConstants;
import com.nttdocomo.dconnect.profile.PhoneProfileConstants;
import com.nttdocomo.dconnect.profile.ProximityProfileConstants;
import com.nttdocomo.dconnect.profile.SettingsProfileConstants;
import com.nttdocomo.dconnect.profile.SystemProfileConstants;
import com.nttdocomo.dconnect.profile.VibrationProfileConstants;
import com.nttdocomo.dconnect.utils.AuthProcesser;
import com.nttdocomo.dconnect.utils.AuthProcesser.AuthorizationHandler;

import android.app.Activity; 
import android.content.Context; 
import android.os.Bundle; 
import android.os.Looper; 
import android.view.View; 
import android.view.View.OnClickListener; 
import android.widget.Button; 
import android.widget.Toast; 

public class MainActivity extends Activity implements OnClickListener {
    private Button mButton1;
    private Button mButton2;
    private Context mContext;
    
    private String mClientId;
    private String mClientSecret;
    private String mAccessToken;
    private ErrorCode mError;
    /**
     * Local OAuthに使用するスコープ一覧.
     */
    private String[] scopes = {
        AuthorizationProfileConstants.PROFILE_NAME,
        BatteryProfileConstants.PROFILE_NAME,
        ConnectProfileConstants.PROFILE_NAME,
        DeviceOrientationProfileConstants.PROFILE_NAME,
        FileDescriptorProfileConstants.PROFILE_NAME,
        FileProfileConstants.PROFILE_NAME,
        MediaPlayerProfileConstants.PROFILE_NAME,
        MediaStreamRecordingProfileConstants.PROFILE_NAME,
        NetworkServiceDiscoveryProfileConstants.PROFILE_NAME,
        NotificationProfileConstants.PROFILE_NAME,
        PhoneProfileConstants.PROFILE_NAME,
        ProximityProfileConstants.PROFILE_NAME,
        SettingsProfileConstants.PROFILE_NAME,
        SystemProfileConstants.PROFILE_NAME,
        VibrationProfileConstants.PROFILE_NAME,

        // 独自プロファイル
        "light",
        "camera",
        "temperature",
        "dice",
        "sphero",
        "drive_controller",
        "remote_controller",
```

ここまでの作成を終えた後、このサンプルをインストールして起動すると、以下のような画面が表示される。

![image18.png](DeviceConnectApplicationManual/image18.png)


「Get AccessToken」Buttonを押す事で、AccessToken取得処理が実行され、認証画面が表示される。

![image19.png](DeviceConnectApplicationManual/image19.png)


認証を行うと、ToastでAccessTokenが表示される。

![image20.png](DeviceConnectApplicationManual/image20.png)


### 3.2. NetworkServiceDiscoveryの実装
デバイス一覧を取得するためのNetworkServiceDiscoveryの実装を行う。
画面にボタンを追加して、ボタン押下でNetworkServiceDiscovery処理を行わせるように実装する。
また、Toastで表示していた応答を、EditTextにて表示できるように変更も行う。

```res/layout/main_activity.xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="${relativePackage}.${activityClass}" >

    <Button android:id="@+id/button1"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="System" />

    <Button android:id="@+id/button2"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentLeft="true"
        android:layout_below="@+id/button1"
        android:text="Get AccessToken" />

    <Button android:id="@+id/button3"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentLeft="true"
        android:layout_below="@+id/button2"
        android:text="Network Service Discovery" />

    <EditText
        android:id="@+id/editText1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignParentLeft="true"
        android:layout_alignParentRight="true"
        android:ems="10"
        android:inputType="textMultiLine" >
        
        <requestFocus />
    </EditText>

</RelativeLayout>
```

```MainActivity.java
package com.example.androidappsample;

import java.io.IOException;
import java.net.URISyntaxException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import org.apache.http.HttpResponse; 
import org.apache.http.client.methods.HttpGet; 
import org.apache.http.client.methods.HttpUriRequest;
import org.apache.http.impl.client.DefaultHttpClient; 
import org.apache.http.util.EntityUtils; 

import com.nttdocomo.dconnect.message.DConnectMessage;
import com.nttdocomo.dconnect.message.DConnectMessage.ErrorCode;
import com.nttdocomo.dconnect.message.basic.message.DConnectResponseMessage;
import com.nttdocomo.dconnect.message.http.impl.factory.HttpMessageFactory;
import com.nttdocomo.dconnect.profile.AuthorizationProfileConstants;
import com.nttdocomo.dconnect.profile.BatteryProfileConstants;
import com.nttdocomo.dconnect.profile.ConnectProfileConstants;
import com.nttdocomo.dconnect.profile.DeviceOrientationProfileConstants;
import com.nttdocomo.dconnect.profile.FileDescriptorProfileConstants;
import com.nttdocomo.dconnect.profile.FileProfileConstants;
import com.nttdocomo.dconnect.profile.MediaPlayerProfileConstants;
import com.nttdocomo.dconnect.profile.MediaStreamRecordingProfileConstants;
import com.nttdocomo.dconnect.profile.NetworkServiceDiscoveryProfileConstants;
import com.nttdocomo.dconnect.profile.NotificationProfileConstants;
import com.nttdocomo.dconnect.profile.PhoneProfileConstants;
import com.nttdocomo.dconnect.profile.ProximityProfileConstants;
import com.nttdocomo.dconnect.profile.SettingsProfileConstants;
import com.nttdocomo.dconnect.profile.SystemProfileConstants;
import com.nttdocomo.dconnect.profile.VibrationProfileConstants;
import com.nttdocomo.dconnect.utils.AuthProcesser;
import com.nttdocomo.dconnect.utils.URIBuilder;
import com.nttdocomo.dconnect.utils.AuthProcesser.AuthorizationHandler;
 
import android.app.Activity; 
import android.content.Context; 
import android.os.Bundle; 
import android.os.Looper; 
import android.view.View; 
import android.view.View.OnClickListener; 
import android.widget.Button; 
import android.widget.EditText;
import android.widget.Toast; 

public class MainActivity extends Activity implements OnClickListener {
    private Button mButton1;
    private Button mButton2;
    private Button mButton3;
    private Context mContext;
    private EditText mEditText1;
    
    private String mClientId;
    private String mClientSecret;
    private String mAccessToken;
    private ErrorCode mError;
    
    private List<SmartDevice> devices = null;

    /**
     * Local OAuthに使用するスコープ一覧.
     */
    private String[] scopes = {
        AuthorizationProfileConstants.PROFILE_NAME,
        BatteryProfileConstants.PROFILE_NAME,
        ConnectProfileConstants.PROFILE_NAME,
        DeviceOrientationProfileConstants.PROFILE_NAME,
        FileDescriptorProfileConstants.PROFILE_NAME,
        FileProfileConstants.PROFILE_NAME,
        MediaPlayerProfileConstants.PROFILE_NAME,
```


```SmartDevice.java
package com.example.androidappsample;

import java.util.ArrayList;
import java.util.List;

import android.os.Parcel;
import android.os.Parcelable;

/**
 * d-Connect スマートデバイス.
 */
public class SmartDevice implements Parcelable {

    /**
     * Parcelableクリエイター.
     */
    public static final Parcelable.Creator<SmartDevice> CREATOR =
            new Parcelable.Creator<SmartDevice>() {
        public SmartDevice createFromParcel(final Parcel in) {
            return new SmartDevice(in);
        }
        public SmartDevice[] newArray(final int size) {
            return new SmartDevice[size];
        }
    };

    /**
     * デバイス名.
     */
    private String mName;

    /**
     * デバイス種別.
     */
    private String mType;

    /**
     * デバイスID.
     */
    private String mId;

    /**
     * サービスリスト.
     */
    private List<SmartService> mServiceList = new ArrayList<SmartService>();

    /**
     * コンストラクタ.
     * @param id デバイスID
     * @param name デバイス名
     */
    public SmartDevice(final String id, final String name) {
        setId(id);
        setName(name);
    }

    /**
     * Parcelableコンストラクタ.
     * @param in 入力
     */
    private SmartDevice(final Parcel in) {
        setName(in.readString());
        setType(in.readString());
        setId(in.readString());
    }

    @Override
    public int describeContents() {
        return 0;
```

```SmartService.java
package com.example.androidappsample;

/**
 * スマートサービス(プロファイル).
 */
public class SmartService {

    /**
     * プロファイル名.
     */
    private String mName;

    /**
     * コンストラクタ.
     * @param name プロファイル名
     */
    public SmartService(final String name) {
        mName = name;
    }

    @Override
    public String toString() {
        return mName;
    }

    /**
     * プロファイル名を設定する.
     * @param name プロファイル名
     */
    public void setName(final String name) {
        mName = name;
    }

    /**
     * プロファイル名を取得する.
     * @return プロファイル名
     */
    public String getName() {
        return mName;
    }

    /**
     * アイコンを取得する.
     * @return アイコンID
     */
    public int getIconId() {
        return android.R.drawable.ic_menu_info_details;
    }

}
```

ここまでの作成を終えた後、このサンプルをインストールして起動すると、以下のような画面が表示される。

![image21.png](DeviceConnectApplicationManual/image21.png)


「Network Service Discovery」Buttonを押す事で、Network Service Discovery処理が実行され、デバイスの情報が表示される。

![image22.png](DeviceConnectApplicationManual/image22.png)

### 3.3.デバイスプラグインのRESTfulでの問い合わせ処理実装

ここまでの実装で取得した「AccessToken」「DeviceId」を使用して、デバイスプラグインへRESTfulでの問い合わせ処理の実装を行う。
ここでは、画面にボタンを追加して、ボタン押下でNetwork Service Discoveryで最初に発見されたデバイスプラグインに対して、「/System/device」を実行し、その応答を得る実装を行う。

```res/layout/main_activity.xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="${relativePackage}.${activityClass}" >

    <Button android:id="@+id/button1"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="System" />

    <Button android:id="@+id/button2"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentLeft="true"
        android:layout_below="@+id/button1"
        android:text="Get AccessToken" />

    <Button android:id="@+id/button3"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentLeft="true"
        android:layout_below="@+id/button2"
        android:text="Network Service Discovery" />

    <Button android:id="@+id/button4"
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:layout_alignParentLeft="true"
        android:layout_below="@+id/button3"
        android:text="Device" />

    <EditText
        android:id="@+id/editText1"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_alignParentBottom="true"
        android:layout_alignParentLeft="true"
        android:layout_alignParentRight="true"
        android:ems="10"
        android:inputType="textMultiLine" >
        
        <requestFocus />
    </EditText>

</RelativeLayout>
```

```MainActivity.java
package com.example.androidappsample;

import java.io.IOException;
import java.net.URISyntaxException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import org.apache.http.HttpResponse; 
import org.apache.http.client.methods.HttpGet; 
import org.apache.http.client.methods.HttpUriRequest;
import org.apache.http.impl.client.DefaultHttpClient; 
import org.apache.http.util.EntityUtils; 

import com.nttdocomo.dconnect.message.DConnectMessage;
import com.nttdocomo.dconnect.message.DConnectMessage.ErrorCode;
import com.nttdocomo.dconnect.message.basic.message.DConnectResponseMessage;
import com.nttdocomo.dconnect.message.http.impl.factory.HttpMessageFactory;
import com.nttdocomo.dconnect.profile.AuthorizationProfileConstants;
import com.nttdocomo.dconnect.profile.BatteryProfileConstants;
import com.nttdocomo.dconnect.profile.ConnectProfileConstants;
import com.nttdocomo.dconnect.profile.DeviceOrientationProfileConstants;
import com.nttdocomo.dconnect.profile.FileDescriptorProfileConstants;
import com.nttdocomo.dconnect.profile.FileProfileConstants;
import com.nttdocomo.dconnect.profile.MediaPlayerProfileConstants;
import com.nttdocomo.dconnect.profile.MediaStreamRecordingProfileConstants;
import com.nttdocomo.dconnect.profile.NetworkServiceDiscoveryProfileConstants;
import com.nttdocomo.dconnect.profile.NotificationProfileConstants;
import com.nttdocomo.dconnect.profile.PhoneProfileConstants;
import com.nttdocomo.dconnect.profile.ProximityProfileConstants;
import com.nttdocomo.dconnect.profile.SettingsProfileConstants;
import com.nttdocomo.dconnect.profile.SystemProfileConstants;
import com.nttdocomo.dconnect.profile.VibrationProfileConstants;
import com.nttdocomo.dconnect.utils.AuthProcesser;
import com.nttdocomo.dconnect.utils.URIBuilder;
import com.nttdocomo.dconnect.utils.AuthProcesser.AuthorizationHandler;
 
import android.app.Activity; 
import android.content.Context; 
import android.os.Bundle; 
import android.os.Looper; 
import android.view.View; 
import android.view.View.OnClickListener; 
import android.widget.Button; 
import android.widget.EditText;
import android.widget.Toast; 

public class MainActivity extends Activity implements OnClickListener {
    private Button mButton1;
    private Button mButton2;
    private Button mButton3;
    private Button mButton4;
    private Context mContext;
    private EditText mEditText1;
    
    private String mClientId;
    private String mClientSecret;
    private String mAccessToken;
    private ErrorCode mError;
    
    private List<SmartDevice> devices = null;

    /**
     * Local OAuthに使用するスコープ一覧.
     */
    private String[] scopes = {
        AuthorizationProfileConstants.PROFILE_NAME,
        BatteryProfileConstants.PROFILE_NAME,
        ConnectProfileConstants.PROFILE_NAME,
        DeviceOrientationProfileConstants.PROFILE_NAME,
        FileDescriptorProfileConstants.PROFILE_NAME,
```

ここまでの作成を終えた後、このサンプルをインストールして起動すると、以下のような画面が表示される。

![image23.png](DeviceConnectApplicationManual/image23.png)


「Get AccessToken」Button を押下し、認証を行い、AccessTokenを取得する。

![image24.png](DeviceConnectApplicationManual/image24.png)

![image25.png](DeviceConnectApplicationManual/image25.png)

「Network Service Discovery」Buttonを押下し、デバイス一覧を取得する。

![image26.png](DeviceConnectApplicationManual/image26.png)

「Device」Buttonを押下し、デバイスの情報を取得する。この例では、サンプルのデバイスプラグインのデバイス情報が表示される。

![image27.png](DeviceConnectApplicationManual/image27.png)

―以上―




