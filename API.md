# Plugin API list
Plugin provide set of functions to work with notifications.  
After registration with ChatEngine (as shown in plugin [configuration](Configuration)), new property appear for `Me` called `notifications` - this is entry point for calling API and handling events.  
**NOTE:** ChatEngine create `Me` instance only after connection and it became available for usage only when `$.ready` event emitted by ChatEngine.