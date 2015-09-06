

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
```