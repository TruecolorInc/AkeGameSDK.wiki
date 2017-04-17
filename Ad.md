
## 广告对接


### 1. 导入相关依赖

1. 导入qianxun_game_sdk.jar

####  mobvista

1.Eclipse 导入ad-mobvista_lib,按如下步骤将其导入:

> 1. 右键点击你的工程，然后选择“import”；
> 2. 在Import对话框中选择“Existing Projects into Workspace”； 
> 3. 在import对话框“Browse”选择ad-mobvista_lib项目； 
> 4. 在Projects中选择“ad-mobvista_lib”，并点击“Finish”。

2.AndroidStudio 

- 在build.gradle 文件下添加千寻maven仓库

```
repositories {
    maven {
        url "http://maven.1kxun.com"
    }
}
```

- dependencies标签下添加如下依赖

```
    compile 'com.mobvista.msdk:common:8.1.15'    
    compile 'com.mobvista.msdk:videocommon:8.1.15'
    compile 'com.mobvista.msdk:reward:8.1.15'
    compile 'com.mobvista.msdk:mvjscommon:8.1.15'
    compile 'com.mobvista.msdk:playercommon:8.1.15' 
```

### 2. 更新 AndroidManifest.xml

```
    <uses-permission android:name="android.permission.INTERNET"/>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE"/>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
    <uses-permission android:name="android.permission.READ_PHONE_STATE"/>
    <uses-permission android:name="com.android.vending.BILLING"/>
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW"/>
    <uses-permission android:name="android.permission.GET_TASKS"/>
    <uses-permission android:name="android.permission.CHANGE_CONFIGURATION"/>
    
    
        <!-- sdk manifest -->
        <activity
            android:name="com.qianxun.game.sdk.QianxunActivity"
            android:configChanges="orientation|screenSize|keyboard|keyboardHidden"
            android:theme="@android:style/Theme.Translucent.NoTitleBar"/>

        <activity android:name="com.qianxun.game.sdk.account.QxAuthorizeActivity"
        android:screenOrientation="portrait"/>

        <!--开屏-->
        <activity
            android:name="com.qianxun.game.sdk.QxSplashActivity"
            android:theme="@android:style/Theme.Translucent"/>

        <activity
            android:name="com.google.android.gms.ads.AdActivity"
            android:configChanges="keyboard|keyboardHidden|orientation|screenLayout|uiMode|screenSize|smallestScreenSize"/>

		<!--${applicationId} Eclipse 换成包名-->
        <provider
            android:name="com.qianxun.game.sdk.account.QxAccountProvider"
            android:authorities="${applicationId}.qxaccountcontentprovider"
            android:exported="true"
            android:grantUriPermissions="true"/>
   
        <!--Vungle-->
        <activity
            android:name="com.vungle.publisher.VideoFullScreenAdActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>

        <activity
            android:name="com.vungle.publisher.MraidFullScreenAdActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>

        <!--MobVista-->
        <activity
            android:name="com.mobvista.msdk.reward.player.MVRewardVideoActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:screenOrientation="landscape"
            android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>

        <!--StartApp-->
        <service android:name="com.startapp.android.publish.common.metaData.PeriodicMetaDataService"/>
        <service android:name="com.startapp.android.publish.common.metaData.InfoEventService"/>

        <receiver android:name="com.startapp.android.publish.common.metaData.BootCompleteListener">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
            </intent-filter>
        </receiver>

        <activity
            android:name="com.startapp.android.publish.ads.list3d.List3DActivity"
            android:theme="@android:style/Theme"/>

        <activity
            android:name="com.startapp.android.publish.adsCommon.activities.OverlayActivity"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@android:style/Theme.Translucent"/>

        <activity
            android:name="com.startapp.android.publish.adsCommon.activities.FullScreenActivity"
            android:configChanges="orientation|keyboardHidden|screenSize"
            android:theme="@android:style/Theme"/>
```
 
 <span style = "color:red">只接入悬浮窗广告的话 做完1，2步配置即可</span>

### 3.初始化SDK

确保最先调用如下代码

```
QianxunUtils.onCreate(DemoActivity.this);
```


## 开屏广告 SplashAd

[具体调用参考SplashExample](https://github.com/xuxu5112/QxGameSDKSamples/tree/master/Ad/SplashExample)

- Activity 上下文
- R.layout.layout_frame_splash 你的开屏 自定义布局ResId

```
QianxunUtils.showQxSplash(activity, R.layout.layout_frame_splash);
```



## 插屏广告

[具体调用参考InterstitialExample](https://github.com/xuxu5112/QxGameSDKSamples/tree/master/Ad/InterstitialExample)


1. 初始化插屏广告

```
QianxunUtils.initAdInterstitial(this, new com.truecolor.ad.AdListener() {

            @Override
            public void onReceiveAdFailed(int arg0, int arg1) {

            }

            @Override
            public void onReceiveAd(int arg0) {
                Log.i(TAG, "onReceiveAd = " + arg0);
            }

            @Override
            public void onAdShow(int arg0) {
                Log.i(TAG, "onAdShow = " + arg0);
            }

            /**
             * Called when close Ad. Do your own logic。
             * @param arg0
             */
            @Override
            public void onAdDismiss(int arg0) {
                Log.i(TAG, "onAdDismiss = " + arg0);
                runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        startGame();
                    }
                });
            }

            @Override
            public void onAdClick(int arg0) {
                Log.i(TAG, "onAdClick = " + arg0);
            }

            @Override
            public void onAdAction(String arg0) {
                Log.i(TAG, "onAdAction = " + arg0);
            }
        });
```

2. 展示广告

- 返回值 为true 代表展示成功
- 返回值为 false 代码未加载完成会自动 重新加载/继续加载
```
boolean isShow = QianxunUtils.showAdInterstitial();
```



