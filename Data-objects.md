Few object types is used within plugin and their structure will be explained here.

### Notification permissions
Object represent list of notification features which application would like to use.  

| Field | Type | Optional | Description |
|:-:|:-:|:-:|:-|
| alert | Boolean | YES | Whether it should be allowed to present notifications on device (as bar or alert view). |  
| badge | Boolean | YES | Whether it should be allowed to change application badge number with push notification payload or not. |  
| sound | Boolean | YES | Whether it should be allowed to play sound on notification receive or not. |  

### ChatEngine event payload
Object represent any _event_ which is sent or received in [Chat](https://chat-engine-docs.surge.sh/docs/Chat.html). Object contain next fields:  

| Field | Type | Optional | Description |
|:-:|:-:|:-:|:-|
| chat | [Chat](https://chat-engine-docs.surge.sh/docs/Chat.html) | NO | Object contain all information about _event_ source. |  
| event | String | NO | Name of event which has been sent or received. |  
| sender | String | NO | Unique name of [User](https://chat-engine-docs.surge.sh/docs/User.html) which sent this event. |  
| data | Object | NO | Object which contain data sent along with _event_. |  

### Notification payload
Object represent received notification (which has been received by device).  

| Field | Type | Optional | Description |
|:-:|:-:|:-:|:-|
| notification | Object | NO | Object contain original notification payload (which has been appended when _event_ has been published). |  
| foreground | Boolean | NO | Whether notification has been received while application was in foreground or not. |
| userInteraction | Boolean | NO | Whether notification has been delivered in response on user action with interactive notification or used it to launch application. |
| action | [Action](data-objects#interactive-notification-action) | YES | In case if user picked action from interactive notification, it's information will be available in this property. |

### Delivered notification payload
Object represent notification which has been delivered and not disposed from notification center.  

| Field | Type | Optional | Description |
|:-:|:-:|:-:|:-|
| date | Date | NO | Date when notification has been delivered. |  
| data |[Notification](data-objects#notification-payload) | NO | Notification payload object. |  

### Interactive notification action
Object represent user picked action and may contain additional data (from input or provided during category registration).  

| Field | Type | Optional | Description |
|:-:|:-:|:-:|:-|
| category | String | NO | Unique identifier of interactive notification handling category. |  
| identifier | String | NO | Unique action identifier. |
| response | Object | YES | Represent user input information or data which has been passed during category registration. |

### Notification channel
Object represent Android Notification Channel instance.  

| Field | Type | Optional | Description |
|:-:|:-:|:-:|:-|
| id | String | NO | Unique identifier of notification channel. |  
| name | String | NO | Displayable notification channel name. |
| importance | String | YES | Notification layout importance.<br/><br/>**Options (using `NativeModules.CENNotifications`):** `CENNotifications.IMPORTANCE_NONE`, `CENNotifications.IMPORTANCE_MIN`, `CENNotifications.IMPORTANCE_LOW`, `CENNotifications.IMPORTANCE_HIGH` and `CENNotifications.IMPORTANCE_DEFAULT`<br/><br/>**Default:** `CENNotifications.IMPORTANCE_HIGH` |
| vibration | Boolean | YES | Whether device should vibrate upon notification receive.<br/><br/>**Default:** `true` |
| vibrationPattern | Number[] | YES | Sequence of timings for vibration and silence periods.<br/><br/>**Default:** `[1000]` (vibrate once for one second) |
| lights | Boolean | YES | Whether lights should be used on devices which support this feature.<br/><br/>**Default:** `true` |
| lightColor | String | YES | Specify color which should be used in HEX format.<br/><br/>**Default:** `#00FF00` |
| sound | String | YES | Name of sound file from assets which should be played upon notification receive. |  

Please refer to [this](https://developer.android.com/reference/android/app/NotificationChannel.html) documentation to get more information about notification channels.