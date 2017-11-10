[Chat Engine](https://github.com/pubnub/chat-engine) is object oriented event emitter based framework for building chat applications in Javascript. 
But it is possible to integrate it into native iOS and Android applications using Facebook's [React Native](https://facebook.github.io/react-native/).
[React Native](https://facebook.github.io/react-native/) make it possible to use native _JavaScript_ and _Node_ modules within native application.  
This document covers [Chat Engine](https://github.com/pubnub/chat-engine) integration into existing [iOS](https://www.brunophilipe.com/blog/downloads/MyToDo.zip) (from [this](https://www.brunophilipe.com/blog/articles/swift-tutorial-mytodo/) tutorial) 
and [Android](https://github.com/parfeon/android-hello-world/archive/master.zip) projects.  

Table of content:  
  * [Create React Native project](#create-react-native-project)  
  * [Chat Engine server](#chat-engine-server)  
  * [Integration into native applications](#integration-into-native-applications)  
    * [iOS](#integration-into-ios-application)  
      * [Chat demo](#chat-demo)
      + [Standalone](#standalone)
    * [Android](#integration-into-android-application)  
      * [Chat demo](#chat-demo-1)
      + [Standalone](#standalone-1)

## Create React Native project
It is required to follow [React Native](https://facebook.github.io/react-native/)'s pre-requirements for project structure. Known structure allow it 
to run development deployment server (good for application development) and packager launch (when time will come to release or test on Android device).  
1. Create new directory (in our example it will be **ReactChat**). Copy/unzip existing projects into it. Rename folders:   
   * `MyToDo` -> **ios**  
   * `android-hello-work-master` -> **android**  
     
    ![prepare-react-native-project-structure](https://user-images.githubusercontent.com/794617/31861228-39896410-b732-11e7-8c4b-8d8f3d4e598b.gif)  
    <br/>
2. Create `package.json` inside of **ReactChat** with following content:  
    ```json
    {
        "name": "ReactChat",
        "version": "1.0.0",
        "private": true,
        "scripts": {
            "start": "node node_modules/react-native/local-cli/cli.js start"
        },
        "dependencies": {
            "chat-engine": "0.7.x",
            "chat-engine-notifications": "^1.0.10",
            "chat-engine-react-native": "0.0.8",
            "chat-engine-typing-indicator": "0.0.8",
            "react": "^16.0.0-beta.5",
            "react-native": "^0.49.5",
            "react-native-elements": "^0.18.2",
            "react-native-swipeable": "^0.6.0",
            "react-native-vector-icons": "^4.4.2"
        }
    }
    ```  
    `dependencies` also contain few packets which is required only for this example (used by demo application code). They are: 
    `chat-engine-react-native` (messages list and chat input field components), `chat-engine-typing-indicator` ([Chat Engine](https://github.com/pubnub/chat-engine) 
    plugin which allow to send events related to user typing), `react-native-vector-icons` (send button icon) and `react-navigation` (navigation 
    controller stack imitation).
3. Install [Chat Engine](https://github.com/pubnub/chat-engine) and [React Native](https://facebook.github.io/react-native/) with all dependencies 
which is required for their proper operation. Run following command from **ReactChat** directory using terminal:  
    ```shell
    npm install 
    ```
4. Copy [React Native](https://facebook.github.io/react-native/) [this](https://gist.github.com/parfeon/041cb57f21050e60d95f22c25c2b8126/raw/c1dcc18d7631ce05d23f25f7156dab0664a4c028/react-chat-js.zip) demo application into **ReactChat**.  
    ![copy-react-native-chat-sources](https://user-images.githubusercontent.com/794617/31861979-f3363292-b73e-11e7-8096-0777ebb9e357.gif)  
    <br/>
5. Using favorite text/scripts editor modify `src/application.js` from this directory:  
    ```js
    const ChatEngine = ChatEngineCore.create({
      publishKey: '<publish-key>',
      subscribeKey: '<subscribe-key>'
    }, { endpoint: 'http://<server host network address>:3000/insecure' });
    ```
    Replace placeholders with keys from PubNub [account](https://admin.pubnub.com).  
    `server host network address` - network address (not _localhost_ or _127.0.0.1_ but one which is shown in system's network settings) of machine 
    which will be host for this [server](#chat-engine-server).
6. Run [React Native](https://facebook.github.io/react-native/) deployment server (if standalone solution not required at this moment):  
    ```bash
    npm start
    ```

## Chat Engine server
**NOTE:** _This section required while `server.js` functionality not completely migrated to [PubNub Functions](https://www.pubnub.com/products/functions/)_.  
[Chat Engine](https://github.com/pubnub/chat-engine) at this moment require to launch `server.js` which handle chat creation (and PAM if required) to 
manage new users and chat creation.  
Before launch, `server.js` should be patched with _publish_, _subscribe_ and _secret_ keys which has been provided after registration on [admin](https://admin.pubnub.com)
portal.  
Follow next steps to patch and run [Chat Engine](https://github.com/pubnub/chat-engine) server:  
1. From **ReactChat** directory navigate to `node_modules/chat-engine`:  
    ```bash
    cd node_modules/chat-engine
    ```
2. Using favorite text/scripts editor modify `server.js` from this directory:  
    ```js
    let pubnub = new PubNub({
        publishKey: '<publish-key>',
        subscribeKey: '<subscribe-key>',
        secretKey: '<secret-key>'
    });
    ```
    Replace placeholders with keys from PubNub [account](https://admin.pubnub.com).
3. Install `server.js` dependency:  
    ```bash
    npm install express
    ```
4. Run `server.js`:  
    ```bash
    npm start
    ```  

## Integration into native applications
To be able to use native _JavaScript_ and _Node_ modules in native applications, they should be modified to include [React Native](https://facebook.github.io/react-native/)
components on native application language. Integration mostly automated by `CocoaPods` and `Gradle` and only fonts (for demo application) will be copied manually.  
This section also will include steps which will allow to show demo application chat view from native application. Section split into two sub-sections for iOS and Android.  
After React Native project [setup](#create-react-native-project) and chat server [setup](#chat-engine-server) will be completed, integration can be 
proceeded with native applications.    

### Integration into iOS application
[Chat Engine](https://github.com/pubnub/chat-engine) can be integrated into iOS application with following steps:  
1. Navigate to **ios** directory and create `Podfile` (or update existing) with following content:  
    ```ruby
    platform :ios, '10.0'

    target 'MyToDo' do
        pod 'React', :path => '../node_modules/react-native', :subspecs => [
            'Core',
            'BatchedBridge',
            'RCTText',
            'RCTImage',
            'RCTAnimation',
            'RCTLinkingIOS',
            'DevSupport',
            'RCTNetwork',
            'RCTWebSocket'
        ]
        pod 'yoga', :path => '../node_modules/react-native/ReactCommon/yoga'
        pod 'CENNotifications', :path => '../node_modules/chat-engine-notifications'
    end
    ```
    **NOTE:** [React Native](https://facebook.github.io/react-native/) at this moment can't be used as dynamic framework, so if there is `use_frameworks!` 
    in `Podfile` - it should be removed.  
2. Call following command from **ios** directory to install `CocoaPods` dependencies:  
    ```bash
    pod install
    ```

#### Chat demo
Next steps describe how to add action into existing iOS application which will present view controller with chat powered by [Chat Engine](https://github.com/pubnub/chat-engine) 
and [React Native](https://facebook.github.io/react-native/) (to render it):  
1. Drag&Drop `MaterialIcons.ttf` from `node_modules/react-native-vector-icons/Fonts` directory into Xcode project.  
    ![add-font-to-ios-project](https://user-images.githubusercontent.com/794617/31862576-df1dab5a-b748-11e7-8be0-a998b47d1c7f.gif)  
    <br/>
2. Enable `Remote notifications` _Background Mode_ as shown on screen below:  
    ![Background modes: Remote notifications](https://user-images.githubusercontent.com/794617/32483212-b207a23a-c3a3-11e7-9386-3602dc7e7774.png)
    <br/>
    This will allow `seen` feature work correctly (it is possible using plugin's [API](https://github.com/pubnub/chat-engine-push-notifications/wiki/api#mark-notification-as-seen) mark particular notification as `seen` and die notification from other devices.
2. Create _bridging header_ with following content:  
    ```objc
    #import <CENNotifications/CENNotifications.h>
    #import <React/RCTRootView.h>
    ```
    Here is steps to create _bridging header_:  
    ![add-bridging-header](https://user-images.githubusercontent.com/794617/31862745-bcc55820-b74b-11e7-8670-33efc7a738f0.gif)  
    <br/>
3. Modify `AppDelegate.swift` with code which allow to handle notifications:  
    ```swift
    func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
        CENNotifications.application(application, didFinishLaunchingWithOptions: launchOptions)
        return true
    }
    
    func application(_ application: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data) {
        CENNotifications.application(application, didRegisterForRemoteNotificationsWithDeviceToken: deviceToken)
    }
    
    func application(_ application: UIApplication, didFailToRegisterForRemoteNotificationsWithError error: Error) {
        CENNotifications.application(application, didFailToRegisterForRemoteNotificationsWithError: error)
    }

    func application(_ application: UIApplication, didReceiveRemoteNotification userInfo: [AnyHashable : Any],
                     fetchCompletionHandler completionHandler: @escaping (UIBackgroundFetchResult) -> Void) {
        CENNotifications.application(application, didReceiveRemoteNotification: userInfo,
                                     fetchCompletionHandler: completionHandler)
    }

    func application(_ application: UIApplication, handleActionWithIdentifier identifier: String?,
                     forRemoteNotification userInfo: [AnyHashable : Any], completionHandler: @escaping () -> Void) {
        CENNotifications.application(application, handleActionWithIdentifier: identifier, forRemoteNotification: userInfo,
                                     completionHandler: completionHandler)
    }

    func application(_ application: UIApplication, handleActionWithIdentifier identifier: String?,
                     forRemoteNotification userInfo: [AnyHashable : Any],
                     withResponseInfo responseInfo: [AnyHashable : Any], completionHandler: @escaping () -> Void) {
        CENNotifications.application(application, handleActionWithIdentifier: identifier, forRemoteNotification: userInfo,
                                     withResponseInfo: responseInfo, completionHandler: completionHandler)
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter, didReceive response: UNNotificationResponse,
                                withCompletionHandler completionHandler: @escaping () -> Void) {
        CENNotifications.userNotificationCenter(center, didReceive: response, withCompletionHandler: completionHandler)
    }

    func userNotificationCenter(_ center: UNUserNotificationCenter, willPresent notification: UNNotification,
                                withCompletionHandler completionHandler: @escaping (UNNotificationPresentationOptions) -> Void) {
        CENNotifications.userNotificationCenter(center, willPresent: notification, withCompletionHandler: completionHandler)
    }

    // MARK: - Pre-iOS 10 notification delegates

    func application(_ application: UIApplication, didRegister notificationSettings: UIUserNotificationSettings) {
        CENNotifications.application(application, didRegister: notificationSettings)
    }
    ```
5. Create `ChatViewController.swift` with following content:  
    ```swift
    import UIKit
    
    class ChatViewController: UIViewController {
        override func loadView() {
            self.view = RCTRootView.init(bundleURL: URL.init(string: "http://<host network address>:8081/index.ios.bundle?platform=ios"),
                                         moduleName: "ChatApplication",
                                         initialProperties: [:],
                                         launchOptions: [:])
        }
    }
    ```  
    `host network address` - network address (not _localhost_ or _127.0.0.1_ but one which is shown in system's network settings) of machine 
    which will be host for [React Native](https://facebook.github.io/react-native/) deployment server.  
    ![create-chat-view-controller-class](https://user-images.githubusercontent.com/794617/31864609-bf23ee02-b768-11e7-84a7-5b49dabca9a7.gif)  
    <br/>
6. Add interface for chat view controller as follows:  
    ![create-chat-view-controller](https://user-images.githubusercontent.com/794617/31864799-ae6cbcde-b76c-11e7-994d-632f85356692.gif)  
    <br/>
7. Add navigation bar button with action to open Chat view controller:  
    ![add-bar-button-with-action](https://user-images.githubusercontent.com/794617/31864857-ad80cfd0-b76d-11e7-8691-294e9fc8dab8.gif)  
    <br/>
8. Build application on device or simulator: `Cmd+R`  
9. If application has been launched with use of [React Native](https://facebook.github.io/react-native/) deployment server (not [standalone](#standalone) solution) 
it is suggested after launch to open developer menu: **shake** _real device_ or hit `Cmd+D` for simulator.  
   From opened menu pick `Enable Live Reload` - this will make [React Native](https://facebook.github.io/react-native/) deployment server notify 
   clients about change in JS files and will cause application re-render.
   `Reload` - forcefully reload [React Native](https://facebook.github.io/react-native/) application interface.

##### Standalone
To make it possible for device to tun application with [React Native](https://facebook.github.io/react-native/) in it, code bundle should be created 
and embedded into application. Following steps describe this process:  
1. Generate bundle by calling next command from **ReactChat** directory in _Terminal_:  
    ```bash
    react-native bundle --platform ios --max-workers 24 --dev false \
      --entry-file index.ios.js \
      --bundle-output ios/main.jsbundle --assets-dest ios
    ```
    Resulting file will be stored in ios project directory here `ios/main.jsbundle`.  
    **NOTE:** _Be patient, this command may require a lot of time to complete_.  
    **NOTE:** At this moment [React Native](https://facebook.github.io/react-native/)'s bundler use code minification in case if `--dev` is set to 
    `false` - this affect [Chat Engine](https://github.com/pubnub/chat-engine) code (because of minification part of it doesn't work as expected).
2. Drag&Drop `main.jsbundle` from `ios` directory into Xcode project.   
    ![add-jsbundle-to-project](https://user-images.githubusercontent.com/794617/31867336-6bc39b26-b796-11e7-9f48-29b233858deb.gif)  
    <br/>
3. Change code in `ChatViewController.swift` to load [React Native](https://facebook.github.io/react-native/) application from embedded _jsbundle_:  
    ```swift
    class ChatViewController: UIViewController {
        override func loadView() {
            let jsCodeLocation = Bundle.main.url(forResource: "main", withExtension: "jsbundle")
            self.view = RCTRootView.init(bundleURL: jsCodeLocation,
                                         moduleName: "ChatApplication",
                                         initialProperties: [:],
                                         launchOptions: [:])
        }
    }
    ```

### Integration into Android application
Notifications for Android require sine preparations like:  
1. Register application in [Firebase Console](https://console.firebase.google.com)
2. Navigate to new/existing application and click on _Project settings_  
   ![Project settings](https://user-images.githubusercontent.com/794617/32465318-c932abf6-c34b-11e7-9756-3e92dc762640.png)  
    <br/>
3. Pick _Cloud Messaging_ tab.
4. Follow steps to complete _Firebase Cloud Messaging_ configuration.
5. Navigate to _General_ tab and download `google-services.json` file.
With performed steps, application has been created and configured to support Firebase Cloud Messaging.   

[Chat Engine](https://github.com/pubnub/chat-engine) can be integrated into Android application with following steps:  
1. Navigate to **android** directory and create `local.properties` (if not exists) with following content:  
    ```
    sdk.dir=/Users/<current-user>/Library/Android/sdk
    ```
    This file provide information about Android SDK location, so it can be used with project.  
2. Add `chat-engine-notifications` module (using Android studio, because IntelliJ IDEA has issues with this process) as follows:  
    ![Add notifications module](https://user-images.githubusercontent.com/794617/32468431-e6423756-c356-11e7-9a39-29eb4b6b07dc.gif)
    <br/>  
3. Add dependency against `chat-engine-notifications` module as follows:  
    ![Add dependency](https://user-images.githubusercontent.com/794617/32468455-0083337c-c357-11e7-843d-ba1042abf6ce.gif)
    <br/>
4.  Open project's Gradle build configuration `build.gradle` and add local Maven repository for all projects:  
    ```java
    buildscript {
        repositories {
            // ...
            google()
            // ...
        }
        dependencies {
            // ...
            classpath 'com.google.gms:google-services:3.1.1'
            // ...
        }
    }
    
    allprojects {
        repositories {
            // ...
            maven {
                url "$rootDir/../node_modules/react-native/android"
            }
            google()
            // ...
        }
    }
    ```
5. Open module's Gradle build configuration `app/build.gradle` and add dependency against `react-native` module:  
    ```java
    android {
        // ...
        splits {
            abi {
                reset()
                enable true
                universalApk false  // If true, also generate a universal APK
                include "armeabi-v7a", "x86"
            }
        }
        // ...
    }
    
    dependencies {
        // ...
        compile "com.facebook.react:react-native:+"
    }
    
    // This line should be at the bottom of this file.
    apply plugin: 'com.google.gms.google-services'
    ```
6. Make sure to sync Gradle after each build configuration will be changed.  

#### Chat demo
Next steps describe how to add action into existing iOS application which will present view controller with chat powered by [Chat Engine](https://github.com/pubnub/chat-engine) 
and [React Native](https://facebook.github.io/react-native/) (to render it):  
1. Copy `MaterialIcons.ttf` from `node_modules/react-native-vector-icons/Fonts` directory into font assets:    
    * create assets directories if not exists  
        ```bash
        mkdir -p app/src/main/assets/fonts
        ```
    * copy `MaterialIcons.ttf`  
        ```bash
        cp node_modules/react-native-vector-icons/Fonts/MaterialIcons.ttf app/src/main/assets/fonts/MaterialIcons.ttf
        ```
2. Add downloaded `google-services.json` to application's module root directory (same directory where `src` is stored).  
3. Add application build and run configuration:  
    ![add-project-build-target](https://user-images.githubusercontent.com/794617/31865495-7332058c-b778-11e7-98a9-79f1c9e97fc8.gif)  
    <br/>
4. Open application `MainActivity` layout XML file from `app/src/main/res/layout/activity_main.xml` using IDE and add button there:  
    ![add-open-chat-button](https://user-images.githubusercontent.com/794617/31865356-8c3295c6-b776-11e7-8fb4-bccf3a604fcd.gif)  
    <br/>
5. Add new `ChatApplication` class (or update existing _Application_ class) with following code:  
    ```java
    public class ChatApplication extends Application implements ReactApplication {

        private final ReactNativeHost mReactNativeHost = new ReactNativeHost(this) {
            @Override
            public boolean getUseDeveloperSupport() {
                return BuildConfig.DEBUG;
            }

            @Override
            protected List<ReactPackage> getPackages() {
                return Arrays.<ReactPackage>asList(
                        new MainReactPackage(),
                        new CENNotificationsPackage()
                );
            }
        };

        @Override
        public ReactNativeHost getReactNativeHost() { return mReactNativeHost; }

        @Override
        public void onCreate() {
            super.onCreate();
            
            // If debug interface required, additional permissions should be requested for user.
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                if (!Settings.canDrawOverlays(this)) {
                    Intent intent = new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                            Uri.parse("package:" + getPackageName()));
                    startActivity(intent);
                }
            }
            SoLoader.init(this, false);
        }
    }
    ```  
    After code will be passed, IDE will ask to import missed modules to make this code compilable.
6. Add `ChatActivity` with following code:
    ```java
    package pubnub.com.helloworld;
    
    public class ChatActivity extends ReactActivity {
        private ReactInstanceManager mReactInstanceManager;

        @Nullable
        @Override
        protected String getMainComponentName() {
            return "ChatApplication";
        }
    }
    ```  
    After code will be passed, IDE will ask to import missed modules to make this code compilable.
7. Modify `MainActivity` to add code to handle button tap and show Chat activity:  
    ```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        Button button = (Button) findViewById(R.id.openChatButton);
        button.setOnClickListener(new View.OnClickListener() {
        
            @Override
            public void onClick(View view) {
                MainActivity.this.startActivity(new Intent(MainActivity.this, ChatActivity.class));
            }
        });
    }
    ```   
8. `AndroidManifest.xml` from `app/src/main` to add additional permissions and activities:  
    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <manifest xmlns:android="http://schemas.android.com/apk/res/android"
        package="pubnub.com.helloworld" >
        <!-- ...... -->
        <uses-permission android:name="android.permission.INTERNET" />
        <!-- Debug support [start] -->
        <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
        <!-- Debug support [end] -->
        <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
        <!-- ...... -->
        <application android:name=".ChatApplication" ...
     
            <!-- Firebase defaults [start] -->
            <meta-data
                android:name="com.google.firebase.messaging.default_notification_icon"
                android:resource="@mipmap/ic_launcher" />
            <meta-data
                android:name="com.google.firebase.messaging.default_notification_color"
                android:resource="@color/colorAccent" />
            <meta-data
                android:name="com.google.firebase.messaging.default_notification_channel_id"
                android:value="default_notification_channel_id"/>
            <!-- Firebase defaults [end] -->
         
            <!-- ...... -->
            <receiver android:name="com.pubnub.cennotifications.modules.CENNotificationsBroadcastListener">
                <intent-filter>
                    <action android:name="android.intent.action.BOOT_COMPLETED" />
                    <action android:name="com.pubnub.cennotifications.NOTIFICATION_DELETED" />
                </intent-filter>
            </receiver>
        
            <service android:name="com.pubnub.cennotifications.modules.CENNotificationsMessagingService">
                <intent-filter>
                    <action android:name="com.google.firebase.MESSAGING_EVENT"/>
                </intent-filter>
            </service>

            <service android:name="com.pubnub.cennotifications.modules.CENNotificationsInstanceIDListenerService">
                <intent-filter>
                    <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
                </intent-filter>
            </service>
            <!-- ...... -->  
         
            <!-- Debug support [start] -->
            <activity android:name="com.facebook.react.devsupport.DevSettingsActivity" />
            <!-- Debug support [end] -->
            <activity android:name=".ChatActivity"
                      android:label="@string/app_name"
                      android:theme="@style/Theme.AppCompat.Light.NoActionBar" >
            </activity>
     
        </application>
    </manifest>
    ```
    `RECEIVE_BOOT_COMPLETED` permission required to re-schedule notifications to notifications center after device restart.  
    
    Entity within _Debug support start/end_ allow [React Native](https://facebook.github.io/react-native/) display debug activity over application 
    interface.  
    Entity within _Firebase defaults start/end_ allow provide Firebase with information about default notification icon and color (if not passed in notification payload of predefined format). Also it specify name of default notification channel to which notifications will be sent (if not specified in notification payload from [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html).  
    If application already has classes for `FirebaseInstanceIdService` and `FirebaseMessagingService`, then they should be modified as follows:  

    * To class which extends `FirebaseInstanceIdService`:  
        ```java
        @Override
        public void onTokenRefresh() {
            /// ...
            CENNotificationsHelper.storeRegistrationToken(this, registrationToken);
            CENNotifications.onRegistrationComplete(this, registrationToken);
            /// ...
        ```  
        This will allow to handle changes in device's registration token which is used to receive notifications from [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) chats.
    * To class which extends `FirebaseMessagingService`:
        ```java
        @Override
        public void onMessageReceived(RemoteMessage remoteMessage) {
            /// ...
            CENNotifications.onNotification(this, remoteMessage, null);
            /// ...
        }
        ```
9. Add following code to launcher activity (if no specific activity should be open with notification) to handle notification:  
    ```java
    @Override
    public void onNewIntent(Intent intent) {
        CENNotifications.onNotification(this, intent, null);
    }
    ```
10. Build application on device or simulator: `Ctrl+R`  
11. If application has been launched with use of [React Native](https://facebook.github.io/react-native/) deployment server (not [standalone](#standalone-1) solution) 
it is suggested after launch to open developer menu: **shake** _real device_ or hit `Cmd+M` for simulator.  
   From opened menu pick `Enable Live Reload` - this will make [React Native](https://facebook.github.io/react-native/) deployment server notify 
   clients about change in JS files and will cause application re-render.
   `Reload` - forcefully reload [React Native](https://facebook.github.io/react-native/) application interface.

##### Standalone
To make it possible for device to tun application with [React Native](https://facebook.github.io/react-native/) in it, code bundle should be created 
and embedded into application. Following steps describe this process:  
1. Create assets directories (if not exists):  
    ```bash
    mkdir -p android/app/src/main/assets
    ```
2. Generate bundle by calling next command from **ReactChat** directory in _Terminal_:  
    ```bash
    react-native bundle --platform android --reset-cache --max-workers 24 --dev false \
      --entry-file index.android.js --bundle-output android/app/src/main/assets/index.android.bundle \
      --assets-dest android/app/src/main/res/
    ```
    Resulting file will be stored in ios project directory here `android/app/src/main/assets/index.android.bundle`.  
    **NOTE:** _Be patient, this command may require a lot of time to complete_.  
    **NOTE:** At this moment [React Native](https://facebook.github.io/react-native/)'s bundler use code minification in case if `--dev` is set to 
        `false` - this affect [Chat Engine](https://github.com/pubnub/chat-engine) code (because of minification part of it doesn't work as expected).