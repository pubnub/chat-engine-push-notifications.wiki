If custom formatter provided, it is possible to customize how notification will be presented to the user on iOS and/or Android device.  
Payload which returned from formatter should contain keys (for required platforms): `apns` and/or `gcm`.  
Each platform has own requirements for notification payload content.  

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
      
      Notification localization key. This key allow to use `Localizable.strings` file to localize notification title to one of supported languages.  
    * `title-loc-args`  
      * type: `String[]`  
      * required: **false**  
      
      This list of strings used in case if value in `Localizable.strings` which correspond to `title-loc-key` is format string and `title-loc-args` is used to substitute placeholders in localized format string.  
    * `action-loc-key`
      * type: `String`