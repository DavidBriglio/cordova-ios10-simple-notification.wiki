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
