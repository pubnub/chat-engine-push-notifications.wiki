Plug-in provide set of functions to work with notifications.  
After registration with [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html), new property appear for _[Me](https://chat-engine-docs.surge.sh/docs/Me.html)_ called `notifications` - this is entry point for calling API and handling events.  

**NOTE:** [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) create _[Me](https://chat-engine-docs.surge.sh/docs/Me.html)_ instance only after connection and it became available for usage only when `$.ready` event emitted by [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html).  
```js
const ChatEngine = ChatEngineCore.create(
    { publishKey: '<PubNub account publish key>', subscribeKey: '<PubNub account subscribe key>' },
    { endpoint: `http://<local machine network address>:3000/insecure` }
);

ChatEngine.protoPlugin('Me', plugin({
   events: ['$.invite', 'message'],
   platforms: { ios: true, android: true }
));

ChatEngine.on('$.ready', ()=> {
    // ChatEngine.me.notifications - now available.
});
ChatEngine.connect('user', { user: 'data' }, 'secret/password');
```

## Functions

### Get application's icon badge number
This function allow to request this information from native application and get **asynchronous** response through passed _callback_ function.  

`applicationIconBadgeNumber((number) => {})`  
 
| Parameter | Type | Required | Description |
|:-:|:-:|:-:|:-|
| callback  | (number) => {} | true | Used for **asynchronous** response from native module with requested information. |  

**Example:**
```js
...
ChatEngine.me.notifications.applicationIconBadgeNumber(number => 
    console.log(`Application's icon badge number is: ${number}`));
...
```  
**NOTE:** for Android it will return immediately with **-1** as result.  

### Set application's icon badge number
This function allow to change currently displayed application's icon badge number to passed value.  

`setApplicationIconBadgeNumber(number)`  

| Parameter | Type | Required | Description |
|:-:|:-:|:-:|:-|
| number  | Number | true | Value which should be shown on application's icon badge. |  

**Availability:** iOS, Android  

**Example:**
```js
...
ChatEngine.me.notifications.setApplicationIconBadgeNumber(3);
...
```

### Request permissions to use push notifications.
This function allow to request permissions from native application to register device to receive remote notifications.  
**iOS** environment additionally allow to configure which _permissions_ for notifications should be requested and allow to specify notification handling _category_.  
Function return _Promise_ which if required to update interface can be handled.  

`requestPermissions(permissions, categories)`  

| Parameter | Type | Required | Description |
|:-:|:-:|:-:|:-|
| permissions  | [Permissions](data-objects#notification-permissions) | **iOS only** | Object represent notification features which application would like to use. |  
| categories  | [CENotificationCategory](cenotificationcategory)[] | **iOS only** | Array of `CENotificationCategory` instance to configure interactive notifications handling. |  

**Example:**
```js
...
ChatEngine.me.notifications.requestPermissions({alert: true, badge: false, sound: true})
    .then(permissions => console.log('Granted with permissions:', JSON.stringify(permissions)))
    .catch(error => console.log('Permissions request did fail:', error));
...
```  

**NOTE:** for Android it will return immediately with resolved _Promise_ because there is no need to request permissions and registration process starts automatically by [FCM](https://firebase.google.com/docs/cloud-messaging/).  

### Register notification channel
Starting from Android Oreo (8.0) it is required to register notification channel which will be used to route notification. Channel contain basic information about how notifications will be presented when sent to it.  

`registerNotificationChannels(channels)`  

| Parameter | Type | Required | Description |
|:-:|:-:|:-:|:-|
| channels  | [NotificationChannel](data-objects#notification-channel)[] | **Android only** | List of notification channels which contain notification representation configuration. |  

**Example:**
```js
...
ChatEngine.me.notifications.registerNotificationChannels([
    { id: 'cennotifications', name: 'CENNotifications Channel' }
]);
```  
**NOTE:** for iOS this function will return immediately.  

### Register notification actions
It is possible to register listeners for actions which user pick from interactive notification. This function allow to bind action to open specified .  

`registerNotificationActions(actions)`  

| Parameter | Type | Required | Description |
|:-:|:-:|:-:|:-|
| actions  | Object | **Android only** | Object contain notification action names as keys and target activity names as values.<br/>Activity names should be composed relatively to package name (`com.company.app`): `<path-to-class>.<activity-class-name>`<br/>Special names available: `default` (to use launcher activity) and `none` (simply forward user decision to JS side) |  

**Example:**
```js
...
ChatEngine.me.notifications.registerNotificationActions({ Accept: 'JoinScreen', Reject: 'none' }));
```  
**NOTE:** for iOS this function will return immediately.  

### Get initial notification
This function allow to receive notification which has been used to open application.  
Notification will be sent along with `$.notifications.received` event.

`deliverInitialNotification()`

**Example:**
```js
...
ChatEngine.me.notifications.deliverInitialNotification();
...
```

### Get initial notification
This function allow to receive notification which has been used to open application.  
Notification will be sent along with `$.notifications.received` event.

`deliverInitialNotification()`

**Example:**
```js
...
ChatEngine.me.notifications.deliverInitialNotification();
...
```

### Get list of all delivered notifications
This function allow **asynchronously** request native module to get list of all notifications which has been sent by [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) and delivered to user's device and return them through passed _callback_ function.  

`deliveredNotifications((notifications) => {})`  

| Parameter | Type | Required | Description |
|:-:|:-:|:-:|:-|
| callback  | (notifications) => {} | true | Used for **asynchronous** response from native module with requested information. `notifications` - list of [Notification](data-objects#notification-payload) objects.  |  

**Example:**
```js
...
ChatEngine.me.notifications.deliveredNotifications(notifications =>
    notifications.forEach(notification => { // Handle notification }));
...
```

### Mark notification as seen
This function allow to mark single notification (sent from [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html)) as `seen` on all devices where it has been delivered.

`markNotificationAsSeen(notifications)`  

| Parameter | Type | Required | Description |
|:-:|:-:|:-:|:-|
| callback  | [Notification](data-objects#notification-payload) | true | Notification which should be marked by native module as 'seen'. |  

**Example:**
```js
...
ChatEngine.on('$.ready', () => {
    ChatEngine.me.notifications.on('$.notifications.received', (notification) => {
        console.log(`Received notification: ${JSON.stringify(notification.notification)}`);
        ChatEngine.me.notifications.markNotificationAsSeen(notification);
    });
});
...
```

### Mark all notifications as seen
This function allow to mark all notifications (sent from [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html)) as `seen` on all devices where it has been delivered.

`markAllNotificationAsSeen()`  

**Example:**
```js
...

ChatEngine.on('$.ready', () => {
    ChatEngine.me.notifications.markAllNotificationAsSeen();
});
...
```