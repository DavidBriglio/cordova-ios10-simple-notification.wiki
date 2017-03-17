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
| action(#) | No | No | These are string values that represent notification actions. |

Actions can be added like so:
```javascript
//No Actions
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time)

//One Action
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time, action1)

...

//Four Actions (Max)
cordova.plugins.ios10.simpleNotification.schedule(id, title, subtitle, body, time, action1, action2, action3, action4)
```

## setHandler
Sample:
```javascript
cordova.plugins.ios10.simpleNotification.setHandler(function(actionName){console.log(actionName);});
```

This function takes in a single argument, which is the function you want to assign to handling notification and action clicks. When a notification body is clicked, the handler function will receive "com.apple.UNNotificationDefaultActionIdentifier". When an action is clicked, the function will receive the name of the action that was clicked.

Example:
```javascript
cordova.plugins.ios10.simpleNotification.schedule("1","Title","","Test",0,"Action1", "Action2");
```
If Action1 was clicked, the handler would log the input (as the sample at the top of this section shows) "Action1" in the console.

## remove

This method will remove any pending or active notifications that match the ID parameter given.

Sample:
```javascript
cordova.plugins.ios10.simpleNotification.schedule("1","Title","","Test",0,"Action1", "Action2");
cordova.plugins.ios10.simpleNotification.remove("1");
```
The code above will schedule and immediately remove the notification, without the user seeing anything.