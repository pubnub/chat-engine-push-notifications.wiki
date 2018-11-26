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
}));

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
* `messageKey`:
  * type: `String`  
  * required: **false**  
  * default: `message`  
  
  Name of key under which stored published message, which should be handled by default formatter.  
  **Example:**  
  ```js
  { messageKey: 'text' }
  ```  
* `markAsSeen`:  
  * type: `Boolean`  
  * required: **false**  
  * default: `false`  
  
  This option allow to configure plug-in to automatically mark received notification as seen and remove it from notification center. Notification center will be updated on all user's devices which has been used with [Chat Engine](https://chat-engine-docs.surge.sh/docs/index.html) and this plugin.  
  It is also possible to use provided [API](#) to manually mark received notification (but original payload of notification should be passed to this function).  
* `formatter`:  
  * type: _function(payload: [ChatEnginePayload](data-objects#chatengine-event-payload))_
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
      const payloadData = payload.data;
      return { 
          apns: { aps: { alert: { title } }, payload: payloadData },
          gcm: { data: { contentTitle: title, payload: payloadData } } 
      }
  } }

  // Example of notification formatter only for 'message' events and default handling of '$.invite'.
  { formatter: (payload) => {
      let notificationPayload = null;
      if (payload.event === 'message') {
          const title = `Received '${payload.event}' from '${payload.sender}'`;
          const targetChat = payload.chat.channel;
          const payloadData = payload.data;
          notificationPayload = { 
              apns: { aps: { alert: { title } }, payload: payloadData },
              gcm: { data: { contentTitle: title, payload: payloadData } } 
          };
      }
      return notificationPayload;
  } }
  ```  
  Check more documentation about notification payload [here](Notification-formatting).