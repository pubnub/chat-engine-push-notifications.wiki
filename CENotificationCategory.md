Interactive notification category allow to describe set of actions which will be presented to the user when notification with corresponding _category_ identifier will be received.  
This object useful only with **iOS** environment and there will be no effect from it in **Android** environment because it will be ignored during permissions request.  

```js
import { CENotificationCategory, CENotificationAction } from 'chat-engine-push-notifications';

const openAction = new CENotificationAction({
    identifier: 'open-action-identifier',
    title: 'Open',
    activationMode: 'foreground',
    options: { foreground: true }
});
const ignoreAction = new CENotificationAction({
    identifier: 'ignore-action-identifier',
    title: 'Ignore',
    options: { background: true, destructive: true }
});
const category = new CENotificationCategory({ 
    identifier: 'my-category-identifier', 
    actions: [openAction, ignoreAction] 
});
```

### Constructor
Constructor accept configuration object with following options:  
* `identifier`:  
  * type: `String`  
  * required: **true**  
  
  Unique category identifier which will be passed along with [action](data-objects#interactive-notification-action) object to help identify further actions for notification.  
* `bodyPlaceholder`:  
  * type: `String`  
  * required: **false**  
  
  This is **iOS 10+ only** options which allow to set placeholder string which is shown in case if used disabled notifications preview.  
* `context`:  
  * type: `String`  
  * required: **false**  
  * variants: `default` and `minimal`
  * default: `minimal`  
  
  This option indicate the amount of space available for displaying actions in a notification.  
  `minimal` - present notification as banner. This representation apply limitation on number of actins which may fit to be displayed. _Make sure to place most important actions at the beginning of `actions` list_.  
  `default` - user-defined (with Settings.app) notification layout. It can be banner or can be as alert on whole screen.  
* `actions`:  
  * type: _[CENotificationAction](cenotificationaction)[]_  
  * required: **true**  
  
  This option provides list of actions which should be suggested to the user when notification with specified category `identifier` will be delivered.