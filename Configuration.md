To be able to use this plug-in, it should be configured and registered with [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html).  
### Install notifications plug-in
Plug-in should be installed within project using next command:  
```bash
npm install chat-engine-notifications
```
### Register with Chat Engine
Plug-in is extension of [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html)'s `Me` object and it should be registered for it. In [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) initialization code add next code:  
```js
import ChatEngineCore from 'chat-engine';
import { plugin } from 'chat-engine-notifications';

const ChatEngine = ChatEngineCore.create(
    { publishKey: '<PubNub account publish key>', subscribeKey: '<PubNub account subscribe key>' },
    { endpoint: `http://<local machine network address>:3000/insecure` }
);

ChatEngine.proto('Me', plugin({
   events: ['$.invite', 'message'],
   platforms: { ios: true, android: true }
));

```
This is all what required to perform minimal configuration.
#### Configuration options
Plug-in configuration object accept few options. Please check list below:   

* `events`:
  * type: `String[]`  
  * required: **true**  

  List of events for which push notification payload should be added.  
  `Events` - is objects which actually sent through **PubNub** real-time network to all remote subscribers. It can be _message_ or [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html)'s _$.invite_ request to join to chat.  
  **Example:**
  ```js
  { events: ['$.invite', 'message'] }
  ```
* `platforms`:  
  * type: `Object`  
  * required: **true**  

  Object should contain two keys: `apns` and `gcm`. _Boolean_ values for keys tell for which platforms push notification payload is expected. If no `formatter` function provided during configuration (or return `null`), this option will be used by **default** formatter (it can format payload for `$.invite` and `message` events).  
  **Example:**
  ```js
  { platforms: { ios: true, android: false } }
  ```  
* `ignoredChats`:  
  * type: `String[]`  
  * required: **false**  
  * default: `['#read.#feed']`  
  
   List of chat names for which push notifications shouldn't be created. If user send message to chat, which in this list, remote users won't receive any notifications, because notification payload won't be attached to _event_.  
  **Example:**  
  ```js
  { ignoredChats: ['chat-engine'] }
  ```  
  In example above, even if not mentioned in array, plugin will add `#read.#feed` to this list.  
* `markAsSeen`:  
  * type: `Boolean`  
  * required: **false**  
  * default: `false`  
  
  This option allow to configure plug-in to automatically mark received notification as seen and remove it from notification center. Notification center will be updated on all user's devices which has been used with [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) and this plugin.  
  It is also possible to use provided [API](#) to manually mark received notification (but original payload of notification should be passed to this function).  
* `formatter`:  
  * type: _function(payload: [Notification](data-objects#chatengine-event-payload))_
  * required: **false**  
  
  This function used by plug-in when it is required to format notification payload which should be added to published _event_.  
  If function not specified, plug-in will try to use formatter function provided to native module (can be set inside of native application).  
  If no formatter provided by user from React Native and native application, plug-in will use default formatter for know events: `$.invite` and `message`.  
  
  Formatter function should return object with `apns` and/or `gcm` keys and appropriate payload for corresponding notification provider.  
  If formatter function return `null` - it mean what native application or default formatter should be used to create notification payload.  
  If formatted function return `{}` - no notification payload will be added to published _event_.  
  **Examples:**
  ```js
  // Example of notification formatter for both platforms.
  { formatter: (payload) => {
      const title = `Received '${payload.event}' from '${payload.sender}'`;
      const targetChat = payload.chat.channel;
      const data = payload.data;
      return { 
          apns: { aps: { alert: { title } }, data },
          gcm: { notification: { title }, data } 
      }
  } }

  // Example of notification formatter only for 'message' events and default handling of '$.invite'.
  { formatter: (payload) => {
      let notificationPayload = null;
      if (payload.event !== '$.invite') {
          const title = `Received '${payload.event}' from '${payload.sender}'`;
          const targetChat = payload.chat.channel;
          const data = payload.data;
          notificationPayload = { 
              apns: { aps: { alert: { title } }, data },
              gcm: { notification: { title }, data } 
          };
      }
      return notificationPayload;
  } }
  ```
### Integration into native applications
This is continuation of [this](https://gist.github.com/parfeon/041cb57f21050e60d95f22c25c2b8126#integration-into-native-applications) manual ([Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) integration into existing application) and describe how to add notifications to [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html).  

#### Integrate with iOS application
Update (or create if doesn't exists) `Podfile` inside of **ios** folder with next content:  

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
Last command which should be run from **ios** folder root is:  

```shell
pod install
```
After installation, now it is possible to use `CENNotifications` native Objective-C library in application (to be able to use it with Swift it should be added to [bridging header](https://gist.github.com/parfeon/041cb57f21050e60d95f22c25c2b8126#chat-demo) created on second step).  
Additionally project settings should be adjusted and additional _Background Mode_ selected: `Remote notifications` like shown below:  
![Background modes: Remote notifications](https://user-images.githubusercontent.com/794617/32463257-f31b0a50-c344-11e7-980b-9da854163e9d.png)
This will allow `seen` feature work correctly (it is possible using plugin's [API](https://github.com/pubnub/chat-engine-push-notifications/wiki/api#mark-notification-as-seen) mark particular notification as `seen` and die notification from other devices.  
To handle remote notification related events, `CENNotifications` class methods should be called:  

```objc
#import <CENNotifications/CENNotifications.h>

- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
    [CENNotifications application:application didRegisterForRemoteNotificationsWithDeviceToken:deviceToken];
}

- (void)application:(UIApplication *)application didFailToRegisterForRemoteNotificationsWithError:(NSError *)error {
    [CENNotifications application:application didFailToRegisterForRemoteNotificationsWithError:error];
}

- (void)application:(UIApplication *)application didReceiveRemoteNotification:(NSDictionary *)userInfo fetchCompletionHandler:(void (^)(UIBackgroundFetchResult))completionHandler {
    [CENNotifications application:application didReceiveRemoteNotification:userInfo fetchCompletionHandler:completionHandler];
}

- (void)application:(UIApplication *)application handleActionWithIdentifier:(NSString *)identifier forRemoteNotification:(NSDictionary *)userInfo
  completionHandler:(void (^)(void))completionHandler {
    [CENNotifications application:application handleActionWithIdentifier:identifier forRemoteNotification:userInfo
                completionHandler:completionHandler];
}

- (void)application:(UIApplication *)application handleActionWithIdentifier:(NSString *)identifier forRemoteNotification:(NSDictionary *)userInfo
   withResponseInfo:(NSDictionary *)responseInfo completionHandler:(void (^)(void))completionHandler {
    [CENNotifications application:application handleActionWithIdentifier:identifier forRemoteNotification:userInfo
                 withResponseInfo:responseInfo completionHandler:completionHandler];
}

- (void)userNotificationCenter:(UNUserNotificationCenter *)center willPresentNotification:(UNNotification *)notification withCompletionHandler:(void (^)(UNNotificationPresentationOptions))completionHandler {
    if (![notification.request.content.userInfo[@"aps"][@"category"] isEqualToString:@"com.pubnub.chat-engine.invite"]) {
        [CENNotifications userNotificationCenter:center willPresentNotification:notification
                           withCompletionHandler:completionHandler];
    } else {
        completionHandler(UNNotificationPresentationOptionAlert);
    }
}

- (void)userNotificationCenter:(UNUserNotificationCenter *)center didReceiveNotificationResponse:(UNNotificationResponse *)response withCompletionHandler:(void (^)(void))completionHandler {
    [CENNotifications userNotificationCenter:center didReceiveNotificationResponse:response withCompletionHandler:completionHandler];
    completionHandler();
}


#pragma mark - Pre-iOS 10 notification delegates

- (void)application:(UIApplication *)application didRegisterUserNotificationSettings:(UIUserNotificationSettings *)notificationSettings {
    [CENNotifications application:application didRegisterUserNotificationSettings:notificationSettings];
}
```

#### Integrate with Android application  
Notifications for Android require sine preparations like:  
1. Register application in [Firebase Console](https://console.firebase.google.com)
2. Navigate to new/existing application and click on _Project settings_  
   ![Project settings](https://user-images.githubusercontent.com/794617/32465318-c932abf6-c34b-11e7-9756-3e92dc762640.png)  
    <br/>
3. Pick _Cloud Messaging_ tab.
4. Follow steps to complete _Firebase Cloud Messaging_ configuration.
5. Navigate to _General_ tab and download `google-services.json` file.
With performed steps, application has been created and configured to support Firebase Cloud Messaging.  

Now android application should be updated to support _Firebase Cloud Messaging_.  
1. Add downloaded `google-services.json` to application's module root directory (same directory where `src` is stored).  
2. Add `chat-engine-notifications` module (using Android studio, because IntelliJ IDEA has issues with this process) as follows:  
    ![Add notifications module](https://user-images.githubusercontent.com/794617/32468431-e6423756-c356-11e7-9a39-29eb4b6b07dc.gif)
    <br/>  
3. Add dependency against `chat-engine-notifications` module as follows:  
    ![Add dependency](https://user-images.githubusercontent.com/794617/32468455-0083337c-c357-11e7-843d-ba1042abf6ce.gif)
    <br/>
4. Modify `AndroidManifest.xml` as follow:  

    ```xml
    <?xml version="1.0" encoding="utf-8"?>
    <manifest xmlns:android="http://schemas.android.com/apk/res/android"
        package="pubnub.com.helloworld" >
        <!-- ...... -->
        <uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
        <!-- ...... -->
        <!-- <application android:name=".ChatApplication" ... -->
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
        <!-- </application> -->
    </manifest>
    ```  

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
5. Open project's Gradle build configuration `build.gradle` and add google services classpath to it:    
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
            google()
            // ...
        }
    }
    ```
6. Open module's Gradle build configuration `app/build.gradle` and add google services at the end of file:  
   ```java
   // ...
   apply plugin: 'com.google.gms.google-services'
   ```
7. Add new package to `ChatApplication.java`:  
    ```java
    // ...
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
    // ...
    ```
    After code will be passed, IDE will ask to import missed modules to make this code compilable.  
8. Add following code to launcher activity (if no specific activity should be open with notification) to handle notification:  
    ```java
    @Override
    public void onNewIntent(Intent intent) {
        CENNotifications.onNotification(this, intent, null);
    }
    ```