

To use Android Local Notifications you have to import [plugin](https://github.com/) to your project. Than edit your AndroidManifest.xml and add a few lines to it

```xml
<receiver android:name="com.area730.localnotif.NotificationReciever"></receiver>
```

and permission to vibrate if you use vibration in your notifications

```xml
<uses-permission android:name="android.permission.VIBRATE" />
```

The notifications are created using **NotificationBuilder **class. Its constructor takes 3 arguments (required notification fields) - id of the notification, title and notification text.

```c#
NotificationBuilder builder = new NotificationBuilder(1, "Notification titile", "Notification body");
```

Then you can add extra options or edit the values of the existing using NotificationBuilder interface.
It supports next options: 

```c#
builder.setTitle(string title);
builder.setBody(string title);

//Set the text that is displayed in the status bar when the notification first arrives.
builder.setTicker(string title);

// Set whether it is a repeating notification. 
//If this is set to true - interval of repetition must be also specified
builder.setRepeating(bool state);

// Set the interval of repetition in milliseconds
builder.setInterval(long interval);

// Set the interval of repetition with TimeSpan.
// e.g. to repeat notification every 2 hours:
// TimeSpan interval = new TimeSpan(2, 0, 0);
// builder.setInterval(interval)
builder.setInterval(TimeSpan intervalTimeSpan);

// Set the small icon resource name to use in the notification layouts
// Icon must be in Plugins/Android/res/drawable folder
// It is used as a MASK
builder.setSmallIcon(string iconResourceName);

// Set the large icon resource name that is shown in the ticker and notification.
// Icon must be in Plugins/Android/res/drawable folder
builder.setLargeIcon(string iconResourceName);

// Set the default notification options that will be used.
// Can be NotificationBuilder.DEFAULT_SOUND, NotificationBuilder.DEFAULT_VIBRATE, NotificationBuilder.DEFAULT_ALL
// e.g. builder.setDefaults(NotificationBuilder.DEFAULT_SOUND | NotificationBuilder.DEFAULT_VIBRATE);
builder.setDefaults(int flag);

// Setting this flag will make it so the notification is automatically canceled when the user clicks it in the panel
builder.setAutoCancel(bool state);

// Set the vibration pattern to use.
// details on the pattern can be found here http://developer.android.com/reference/android/os/Vibrator.html
builder.setVibrate(long [] pattern);
```