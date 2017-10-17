Interactive notification actions allow to describe how notification should be treated after user interaction and whether application should be shown.  
This object useful only with iOS environment and there will be no effect from it in Android environment because it will be ignored during permissions request.  

```js
import { CENotificationAction } from 'chat-engine-notifications';

const action = new CENotificationAction({
    identifier: 'my-action-identifier',
    title: 'My action title',
    activationMode: 'foreground',
    options: { foreground: true }
});
```

### Constructor
Constructor accept configuration object with following options:  
* `identifier`:  
  * type: `String`  
  * required: **true**  
  
  Unique action identifier which will be passed along with [action](data-objects#interactive-notification-action) object to help identify further actions for notification.  
  **Example:**  
  ```js
  { identifier: 'my-action-identifier' }
  ```
* `title`:  
  * type: `String`  
  * required: **true**  
  
  This option allow to set name of action which will be shown to the user along with notification body.  
  **Example:**  
  ```js
  { title: 'My action title' }
  ```
* `activationMode`:  
  * type: `String`  
  * required: **false**  
  * variants: `foreground` and `background`
  * default: `background`  
  
  This is **iOS <10 only** option specify what should happen with application after user tap on this action.  
  `foreground` - application should be brought to foreground.  
  `background` - application should keep running in background execution context.  
  **Example:**  
  ```js
  { activationMode: 'background' }
  ```
* `authenticationRequired`:  
  * type: `Boolean`  
  * required: **false**  
  
  This is **iOS <10 only** option indicate whether user user should be requested to unlock his device to complete this action.  
  **Example:**  
  ```js
  { authenticationRequired: false }
  ```
* `destructive`:  
  * type: `Boolean`  
  * required: **false**  
  
  This is **iOS <10 only** option indicate whether action usage should lead to delivered notification dispose.  
  **Example:**  
  ```js
  { destructive: true }
  ```
* `behavior`:  
  * type: `String`  
  * required: **false**  
  * variants: `default` and `textInput`
  * default: `default`  
  
  This option indicate how user's action should be handled.  
  `default` - action passed to native application delegate without any additional interaction with user.  
  `textInput` - user will be presented with text input field and submission button. When user will tap on submission button, action will be passed to native application delegate along with inputed data.  
  **Example:**  
  ```js
  { behavior: 'textInput' }
  ```
* `textInput`:  
  * type: `Object`  
  * required: **false**  
  
  This option should be used with `textInput` behavior and describe placeholder and submit button of presented text input interface.  
  **Example:**  
  ```js
  { behavior: 'textInput', textInput: { title: 'Send', placeholder: 'Input message here...' } }
  ```
* `options`:  
  * type: `Object`  
  * required: **false**  
  
  This is **iOS 10+ only** option which unify few options for iOS < 10. Depending from required configuration, object may contain boolean values for next keys: `authenticationRequired`, `destructive` and `foreground`. If value is set to `true`, it will be applied.  
  **Example:**  
  ```js
  { options: { authenticationRequired: true, foreground: false } }
  ```

  If it is required for actions to properly work for iOS <10 and iOS 10+ - configuration should include corresponding keys (`options` basically duplicate `authenticationRequired`, `destructive` and `activationMode`). Native module, depending from iOS version will create corresponding action instances.