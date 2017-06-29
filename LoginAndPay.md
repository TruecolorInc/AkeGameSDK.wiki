## SDK对接文档（登录、支付）
### 1、简介 
千寻游戏SDK（Android）是千寻官方推出的游戏SDK在Android平台上的版本（以下简称SDK）。本文档用于指导合作方快速接入Android千寻SDK，本SDK为安卓游戏提供登录、注册、支付等功能。

本文档面向的读者是安卓游戏的 CP 接入技术,包括客户端和服务器端工程师。
#### 1.1、zip包解压目录
以下使用<SDK_PATH>代表Qianxun_Game_SDK.zip解压后的根目录：

1. JAR包：<SDK_PATH>/libs/qianxun_game_sdk.jar，开发时导入工程中；
2. SO文件：<SDK_PATH>/libs，开发时导入工程中； 
3. facebook-sdk目录：facebook-sdk项目，开发时导入工程中；
4. google-play-services-lib目录：google play services项目，开发时导入工         程中；

5. 示例:

[https://github.com/TruecolorInc/QxGameSDK](https://github.com/TruecolorInc/QxGameSDK)


### 2、运行环境
可运行于Android2.3（APILevel 8）及以上版本。
### 3、接入流程
#### 3.1、游戏授权
  SDK服务器将针对游戏包名进行鉴权,未经授权的包名将不允许登陆SDK。
  
  请CP接入技术在接入初始向 SDK 技术人员确认包名是否已经授权,并向 SDK 技术人员确认服务器充值回调(支付结果通知)是否已配置为正确的回调地址。 
#### 3.2、导入sdk资源项目
#### 3.2.1、SDK包导入及权限配置（Android Studio）
1. 将jar复制到项目libs目录中；
2. 将so文件复制到src/main/jniLibs目录中；
3. 将facebook-sdk复制到项目目录；
4. 在setting.gradle中添加facebook项目；
include ':facebook-sdk'
5. 在build.gradle中添加引用依赖；  
```gradle
compile project(':facebook-sdk')
compile'com.google.android.gms:play-services:7.5.0'//appsfly需要依赖此包
```

#### 3.2.2、SDK包导入及权限配置（Eclipse）
##### 1. 导入jar包及so文件
将千寻游戏的jar包及so文件复制到您工程的Libs目录下，并按如下步骤导入:

1. 右键点击你的工程，选择“Properties”；
2. 在工程属性对话框左边选择“Java Build Path”；
3. 在工程属性对话框住窗口选择“Libraries”；
4. 点击“Add JARs”，添加千寻游戏jar包；
5. 如Eclipse提示“The library ‘qianxun_game_sdk.jar’ contains native libraries that will not run on the device. ”，在Eclipse Preferences->Android->Build中取消勾选“Force error when external jars contain native libraries”，如下图：
![Alt text](./image/1491362444114.png)


##### 2. 导入facebook-sdk项目
按如下步骤将其导入：

1. 右键点击你的工程，然后选择“import”；
2. 在Import对话框中选择“Existing Projects into Workspace”；
3. 在Import 对话框“Browse”选择facebook-sdk项目；
4. 在Projects中选择“FacebookSdk”，并点击“finish”。

##### 3. 导入google-paly-services项目

按如下步骤将其导入：

1. 右键点击你的工程，然后选择“import”；
2. 在Import对话框中选择“Existing Projects into Workspace”；
3. 在import对话框“Browse”选择google-play-services_lib项目；
4. 在Projects中选择“FacebookSdk”，并点击“Finish”。

##### 4. 增加项目应用依赖

1. 右键点击你的工程，然后选择“Projecties”；
2. 在Properties对话框中选择“Android”；
3. 在Library中选择facebook和google play service项目；
![Alt text](./image/1491362462194.png)

### 3.3、配置文件

#### 3.3.0、添加游戏名称
```xml
<meta-data 
          android:name="qianxun.support.gamename"             android:value="@string/app_name"/>
```

`@string/app_name` 为游戏名称；

#### 3.3.1、在 manifest 中添加permission权限：

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
<uses-permission android:name="com.android.vending.BILLING" />
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
<uses-permission android:name="android.permission.GET_TASKS" />
<uses-permission android:name="android.permission.CHANGE_CONFIGURATION" />
```

#### 3.3.2、添加Activity声明： 

```
<activity
    android:name="com.qianxun.game.sdk.QianxunActivity"
    android:configChanges="orientation|screenSize|keyboard|keyboardHidden "
    android:theme="@android:style/Theme.Translucent.NoTitleBar" />
    
<activity android:name="com.qianxun.game.sdk.account.QxAuthorizeActivity"
            android:screenOrientation="portrait"/>

<!--${applicationId} Eclipse 换成包名-->
<provider
android:name="com.qianxun.game.sdk.account.QxAccountProvider"
            android:authorities="${applicationId}.qxaccountcontentprovider"
            android:exported="true"
            android:grantUriPermissions="true"/>

            
```
#### 3.3.3、添加授权验证声明：

APPKEY 、APPPAYKEY、APPPAYSECRET需要向千寻运营人员获取：

```
<meta-data android:name="qianxun.support.appkey" android:value="APPKEY" />
<meta-data
     android:name="qianxun.support.paykey"
     android:value="$paykey"/>

<meta-data
     android:name="qianxun.support.secretPayKey"
     android:value="$secretPayKey"/>
        
```

#### 3.3.4、添加数据统计声明

##### 1. 千寻数据统计

```
<receiver
 android:name="com.qianxun.game.sdk.MultipleInstallBroadcastReceiver"
    android:exported="true">
    <intent-filter>
        <action android:name="com.android.vending.INSTALL_REFERRER" />
    </intent-filter>
</receiver>
```
##### 2. AppsFlayer数据统计

1.添加第三方统计AppsFlyer，在此需要声明并开启AppsFlyer开关: 

```
<meta-data
    android:name="qianxun.support.appsflyer"
    android:value="true" />

<receiver
    android:name="com.appsflyer.MultipleInstallBroadcastReceiver"
    android:exported="true">
    <intent-filter>
        <action android:name="com.android.vending.INSTALL_REFERRER" />
    </intent-filter>
</receiver>
```

`当声明该receiver时，确保该recevier是所有recevier中的首位。`


2.以及添加appsflyer key:

```
<meta-data
    android:name="com.appsflyer.key"
    android:value="key" />
```

3.声明gms移动服务，如下：

```
<meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />
```
#### 3.3.5、添加Facebook声明：
1. 添加facebook 登录按钮显示开关，如下：
```xml
<meta-data
    android:name="qianxun.support.facebook"
    android:value="true" />
```
在声明的meta-data中设置value为false，则Facebook 登录按钮不显示在登录页面，否则即显示。

2. 在string.xml 中配置facebook app id，如下：
```xml
<meta-data
    android:name="com.facebook.sdk.ApplicationId"
    android:value="@string/facebook_app_id" />
```
3. 添加 FacebookActivity，如下：
```xml
<activity
    android:name="com.facebook.FacebookActivity"
    android:configChanges="keyboard|keyboardHidden|
          screenLayout|screenSize|orientation"
    android:theme="@android:style/
          Theme.Translucent.NoTitleBar" 
/>
```
4. 生成facebook release key hash值：
生成方式：
`keytool -exportcert -alias YOUR_RELEASE_KEY_ALIAS -keystore YOUR_RELEASE_KEY_PATH | openssl sha1 -binary | openssl base64`
请将key hash 提供给sdk运营人员。
### 3.4、接口调用
详情请看 4、接口调用详细介绍
### 3.5、代码混淆
如果您需要使用proguard混淆代码，需确保不要混淆SDK的代码。
请在proguard.cfg文件（或其他混淆文件）尾部添加如下配置：

```java
-dontwarn com.qianxun.**
-keep class com.qianxun.** {*;}

-dontwarn com.truecolor.**
-keep class com.truecolor.** {*;}

-dontwarn com.google.**
-keep class com.google.** {*;}

-dontwarn com.alibaba.fastjson.**
-keep class com.alibaba.fastjson.** {*;}

-dontwarn com.facebook.**
-keep class com.facebook.** {*;}

-dontwarn com.appsflyer.**
-keep class com.appsflyer.** {*;}
```

## 4、接口调用详细介绍
### 4.1、登录接口（必选）
#### 4.1.1、登录流程介绍
![Alt text](./image/1491362266623.png)
#### 4.1.2、登录接口介绍
##### 4.1.2.1、登录接口
功能说明: 
此接口必须是SDK首个被调用的接口,调用该接口SDK将自动完成初始化工作，然后展现登录界面，让用户登录。登录成功后，SDK 将通过回调的形式将登录数据userId , timestamp , sign 传给 CP 方客户端应用 (游戏客户端)。 
接口形式:

```java
public void login(Activity activity, OnLoginListener listener)
```

- activity：Activity实例。
- listener：“登录”回调。

接口示例:

```java
	/*需要在调用类之前做引用 
import com.qianxun.game.sdk.＊; */
QianxunUtils.login(DemoActivity.this, new OnLoginListener() {
    @Override
    public void onLoginSuccess(UserInfo userInfo，long timestamp, String sign) {
/*登录成功回调onLoginSuccess并返回用户千寻userInfo,时间戳timestamp,以及     验证签名sign*/
    }

    @Override
    public void onLoginFailed() {
/*登录失败回调onLoginFailed，进行相应处理*/
    }
});
```
<span style="color:red">注意</span>

- userInfo.gameId 老游戏更新SDK请使用 gameId作为用户唯一标识
- userInfo.qianXunId 新接入游戏使用 qianXunId

当用户输入的账号密码在SDK服务器验证成功后，由CP客户端返回给CP服务器进行加密验证，请在所发起的请求中带上以下数据字段：
● timestamp：登录接口时间戳；长整形
● sign：验证签名。字符串
验证签名的计算方式为：
`sha1(userInfo.gameId + timestamp + secret_key)`，其中secret_key为我们提供的密钥。

### 4.2、查询商品接口（可选）
#### 4.2.1、查询接口介绍
功能说明：
该接口返回该游戏的商品列表及商品详情。
接口形式:

```java
public void query(Activity activity, OnQueryListener listener)
```

- activity：Activity实例； 
- listener：“查询”回调；
接口示例：

```java
QianxunUtils.query(DemoActivity.this, new OnQueryListener() {
    @Override
    public void onQuerySuccess(PayItem[] items) {
/*查询成功返回PayItem数组*/
    }

   @Override
    public void onQueryFailed() {
/*查询失败，进行相应的操作*/
    }
});
```

“查询”接口回调的实体（PayItem）:

```java
public class PayItem {
    public int item_id;
public String name;
    public String price; 
}
```

- item_id: 商品id；
- name：商品名称；
- price:商品单价； 
### 4.3、支付接口（必选）
#### 4.3.1、支付流程介绍
![Alt text](./image/1491362292888.png)

#### 4.3.3、支付接口介绍
功能说明：
游戏调用千寻支付接口，弹出支付界面，用户可在该界面上完成支付。

接口形式：
```java
public void pay(Activity activity, int itemId, String extra, String callBack, OnPayListener listener)
```

-	activity：Activity实例； 
-	itemId：商品id；
-	extra：自定义信息；
-	callBack: “支付”回调。
-	listener：

接口示例:

```java
QianxunUtils.pay(DemoActivity.this, itemId, "extra_data", "callBack",new OnPayListener() {
    @Override
    public void onPaySuccess(int itemId,String extraData) {
/* 支付成功执行相应的操作 */
    }
Override
    public void onPayPending(int itemId,String extraData) {
/* 当关闭支付页面时回调onPayPending等待服务器轮询支付结果，当得到查询结果，会回调onPaySuccess、onPayFailed*/
    }

    @Override
    public void onPayFailed(int itemId,String extraData) {
/* 失败执行相应的操作 */
    }
});
```
### 4.4、修改密码接口（可选）
#### 4.4.1、修改接口介绍
功能说明：
游戏调用千寻修改密码接口，弹出修改密码界面，用户在修改密码页面修改当前帐号密码。
接口形式：

```
public void modifyPassWord(Activity activity, OnModifyPasswordListener listener) 

接口示例:
QianxunUtils.modifyPassWord(DemoActivity.this, new OnModifyPasswordListener() {
    @Override
    public void onModifySuccess() {

    }

    @Override
    public void onModifyFailed() {

    }
});
```

- activity：Activity实例； 
- listener：“修改密码”回调。

### 4.5、登出接口（可选）
#### 4.5.1、登出接口介绍
功能说明：
该接口不会调出任何的UI界面，只是清理当前用户登录的数据。
接口形式:

```java
public void logout(Activity activity, OnLogoutListener listener) 
```

- activity：Activity实例； 
- listener：登出回调。

接口示例:

```
QianxunUtils.logout(DemoActivity.this,new OnLogoutListener() {
    @Override
    public void onLogoutSuccess() {
	/*cp需要在玩家退出游戏时立即调用该接口，从而告知SDK清理用户数据*/
}
});

```
### 4.6、添加数据统计（必选）
在主Activity中重载OnCreate、OnStart、OnStop、OnResume、OnPause、OnDestory方法并调用对应的统计接口。
接口形式：
```java
public void onCreate(Activity activity);
public void OnStart (Activity activity);
public void OnStop (Activity activity);
public void OnResume (Activity activity);
public void OnPause (Activity activity);
public void OnDestory (Activity activity);
接口示例:
@Override
protected void onStart() {
    super.onStart();
    QianxunUtils.onStart(this);
}
……
```
### 4.7、Facebook分享接口（可选）
接口形式：
```java
QianxunUtils.share(Activity.this,new FacebookCallback<Sharer.Result>();
```
接口示例：
```java
QianxunUtils.share(DemoActivity.this,new FacebookCallback<Sharer.Result>() {
    @Override
    public void onSuccess(Sharer.Result result) {
    }
    @Override
    public void onCancel() {
    }
    @Override
    public void onError(FacebookException error) {
    }
});
```

## 5、悬浮窗
该接口请在登录成功后调用，退出游戏时请调用关闭悬浮窗接口；
##### a)	请先在AndroidManifest中注册下面代码：
```xml
<service android:name="com.qianxun.game.sdk.service.FloatWindowService" />
```
##### b)	打开悬浮窗
接口形式：
```java
QianxunUtils.showFloatWindow(this);
```
##### c) 关闭悬浮窗
接口形式：
```java
QianxunUtils.dismissFloatWindow(this);
```
## 6、支付服务端对接
#### 6.1、服务器通知
支付成功的订单，服务器会通知支付接口中的callback_url地址 ，以便厂家进行发货处理
- 1小时内的订单，若未收到正确响应会每隔30秒通知一次
- 超过1小时的订单，若未收到正确响应会每隔1小时通知一次
- 超过1天的订单，若未收到正确响应会每隔1天通知一次
####  请求方式：POST

| 参数 |	类型	|属性	|说明|
--------- | ------ |-------|----
| app_key	|String	|必填|	支付授权码|
| access_token	|String	|必填|	用户登录访问码|
| product_name|	String	|必填|商品名称|
| currency_code	|String	|必填|货币单位（TWD、USD、HKD）|
| amount	|Float|必填|支付金额|
| callback_url	|String|必填|服务器通知地址|
| signature|	String |必填|	签证验证,加密处理方式|
| return_url	|String	|选填|	支付完成网页跳转地址|
| recharge_type	|int	|选填|储值千寻自有货币|
| extra_data	|String |选填	|自定义信息|

Response

```JSON:
{
  "status": "success",
  "message": "error message",
}
```
status 接口返回状态，sucess表示成功，error表示失敗
message 失败原因
只有在JSON的status为success时,才认为通知成功，否则会一直请求callback_url

#### 6.2、加密处理方式
调用支付接口，以及支付系统服务器通知商户系统时，都需要进行签名校验，签名字符串`signature`。

参数按字母顺序排列
SHA1加密方式，在原文串后面拼上secret_key后进行SHA1加密，secret_key为商户的公钥
原文串如下

`access_token + amount + app_key + callback_url + currency_code + extra_data + product_name`

PHP代码示例：

```php
<?php
public function checkSign($secret_key){
  $data = $_POST;
  ksort($data);
  $signature = $data['signature'];
  unset($data['signature']);
  $str = '';
  foreach($data as $key=>$value){
    $str .= $value;
  }
  $current_signature = sha1($str . $secret_key);
  if($current_signature == $signature) return true;
  return false;
}
?>
```
## 7、FAQ
Q:（Google支付）如何加入测试组？
A：请打开链接`https://play.google.com/apps/testing/包名`，加入测试组。

Q:（Google支付）SDK查询接口fail！
A:请先取确认Google play帐号登录正常,如果Google帐号正常，请再检查当前包名是否与授权包名一致，如无上述问题，请联系SDK技术服务人员。

Q:（Google支付）进入Google支付界面出现“此版本的应用为配置为通过Google Play结算。”
A:请确认GooglePlay上传的包名、版本号、版本名称以及签名与当前测试包是否一致。如一致，请联系SDK技术服务人员。
