

###Installation

Import [this plugin](https://assetstore.com) to your Unity project

##Create Notification with code

### Schedule simple notification
**The package contains code samples in Assets/Area730/Notifications/Examples/Scripts folder. Also you can build and run example scene _Assets/Area730/Notifications/IOS/Example_ to test notification.**

The notifications are created using `NotificationBuilder` class. Its constructor takes 3 arguments - `id` of the notification, `title` and `notification text`.

Next example example shows how to schedule the notification that will be shown immediately:

```c#
int id          = 1;
string title    = "Notification titile";
string body     = "Notification body";

NotificationBuilder builder = new NotificationBuilder(id, title, body);
IOSNotifications.scheduleNotification(builder.build());

```

###Schedule delayed notifications
If you want to set delay - call builder.setDelay(int miliseconds) or builder.setDelay(System.TimeSpan delayTime). The next example shows how to create a notification that will be shown in one hour:

```c#
int id          = 1;
string title    = "Notification titile";
string body     = "Notification body";

// Show notification in one hour
TimeSpan delay  = new TimeSpan(1, 0, 0); 

NotificationBuilder builder = new NotificationBuilder(id, title, body);
builder.setDelay(delay);

IOSNotifications.scheduleNotification(builder.build());
```

###Repeating notifications

To set repeating notification you should set notification as repeating and set the time interval.
According to [Apple documntaion](https://developer.apple.com/library/prerelease/watchos/documentation/iPhone/Reference/UILocalNotification_Class/index.html#//apple_ref/occ/instp/UILocalNotification/repeatInterval) it is allowed to repeat notification every:
1. Minute
2. Hour
3. Day
4. Month
5. Year

```c#
int id          = 1;
string title    = "Notification titile";
string body     = "Notification body";

// Show notification in one hour
NotificationBuilder builder = new NotificationBuilder(id, title, body);
builder.setInterval(IntervalUnits.MINUTE);

IOSNotifications.scheduleNotification(builder.build());

```
##Create Notification With Visual Tool
![Notification Editor](https://www.dropbox.com/s/e6jgicfd9xlhazt/notification.png?dl=0)




