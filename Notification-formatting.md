If custom formatter provided, it is possible to customize how notification will be presented to the user on iOS and/or Android device.  
Payload which returned from formatter should contain keys (for required platforms): `apns` and/or `gcm`.  
Each platform has own requirements for notification payload content.  
**NOTE:** Notification payload will contain additional object for each platform from [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) under `cepayload` which will be stored in `apns` root and `gcm.data` objects.  

#### `apns` payload keys

* `alert`
  * type: `String` or `Object`
  * required: **true**  

  When specified as string, it should be UTF-8 string and it will be presented in notification body.  
  Configuration as object allow to specify and localize notification layout using next keys:  
    * `title`
      * type: `String`
      * required: **true**  

      It should be quick explanation of reason why this notification has been sent. Shown in bold above notification `body` message.  
    * `body`
      * type: `String`
      * required: **true**  
      
      Notification message content.
    * `title-loc-key`
      * type: `String`
      * required: **false**  
      
      Notification title localization key. This key allow to use `Localizable.strings` file to localize notification title to one of supported languages.  
    * `title-loc-args`  
      * type: `String[]`  
      * required: **false**  
      
      This list of strings used in case if value in `Localizable.strings` which correspond to `title-loc-key` is format string and `title-loc-args` is used to substitute placeholders in localized format string.  
    * `action-loc-key`
      * type: `String`  
      * required: **false**  
      
      Notification view action localization key. This key allow to use `Localizable.strings` file to localize notification _View_ button with one of supported languages.  
    * `loc-key`  
      * type: `String`  
      * required: **false**  
      
      Notification message localization key. This key allow to use `Localizable.strings` file to localize notification message to one of supported languages.  
    * `loc-args`  
      * type: `String[]`  
      * required: **false**  
      
      This list of strings used in case if value in `Localizable.strings` which correspond to `loc-key` is format string and `loc-args` is used to substitute placeholders in localized format string.  
    * `launch-image`
      * type: `String`  
      * required: **false**  
      
      Name of image file which should be shown during application launch after user tap on notification.  
* `badge`  
  * type: `Number`
  * required: **false**
  
  Value which should be shown on application's icon badge when notification will be received by user's device.  
* `sound`
  * type: `String`  
  * required: **false**  
  
  Name of audio file which should be played when notification will be received.  
* `category`  
  * type: `String`  
  * required: **false**  
  
  Unique name for notification handling category which can be used by system to provide actions for user. Categories registered along with requested permissions with [this](api#request-permissions-to-use-push-notifications) API.  