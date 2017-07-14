# List of methods supported by the plugin

## register

This method must be called before attempting to schedule any notifications. This will make a pop-up asking the user if they want to register notifications. They must say yes for this plugin to function properly.

Sample:
```javascript
cordova.plugins.ios10.simpleNotification.register();
```

## schedule

This is the method used to schedule notifications to the device. This will show the notification if the background is in the foreground or the background.

### Format:
```javascript
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time, action1, action2, action3, action4)
```
| Parameter| Required | Can Be Blank? | Description |
|----------|----------|-------------|----------|
| id       | Yes      | No | This makes the notification identifiable, so that it can be removed. |
| title | Yes | Yes | The title of the notification can be omitted. |
| subtitle | Yes | Yes | This text shows in between the title and body. |
| body | Yes | No | This is the message content of the notification. |
| time | Yes | No | This is the time delay to trigger the notification (in seconds). |
| payload | No | Yes | This is the content (string) that will be passed to the click handler. |
| action(#) | No | No | These are string values that represent notification actions. **WARNING: Do not allow setting action text programmatically, because it may be used to execute unwanted javascript if triggered.**|

Actions can be added like so:
```javascript
//No Actions or payload
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time)

//No Actions
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time, payload)

//One Action
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time, payload, action1)

...

//Four Actions (Max)
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time, payload, action1, action2, action3, action4)
```

## setHandler
Sample:
```javascript
cordova.plugins.ios10.simpleNotification.setHandler(function(actionName, payload){console.log("My Action: " + actionName + ", My Payload: " + payload);});
```

This function takes in a single argument, which is the function you want to assign to handling notification and action clicks. When a notification body is clicked, the handler function will receive "com.apple.UNNotificationDefaultActionIdentifier" and the payload. When an action is clicked, the function will receive the name of the action that was clicked and the payload.

The payload can only be a string value. This can be a JSON string, but must always be a string value that will be passed to the handler.

Example:
```javascript
cordova.plugins.ios10.simpleNotification.schedule("1", "Title", "", "Test", 0, "Payload1", "Action1", "Action2");
```
If Action1 was clicked, the handler would log the input (as the sample at the top of this section shows) "My Action: Action1, My Payload: Payload1" in the console.

Example 2:
```javascript
cordova.plugins.ios10.simpleNotification.schedule("1", "Title", "", "Test", 0, '{ "test":"12345" }', "Action1", "Action2");
```
If Action2 was clicked, the handler would log the input (as the sample at the top of this section shows) "My Action: Action2, My Payload: { "test":"12345" } " in the console.

## remove

This method will remove any pending or active notifications that match the ID parameter given.

Sample:
```javascript
cordova.plugins.ios10.simpleNotification.schedule("1", "Title", "", "Test", 10.0, "Payload", "Action1", "Action2");
cordova.plugins.ios10.simpleNotification.remove("1");
```
The code above will schedule and immediately remove the notification, without the user seeing anything.