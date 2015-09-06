

To use Android Local Notifications you have to import [plugin](https://github.com/) to your project.


The notifications are created using **NotificationBuilder** class. Its constructor takes 3 arguments (required notification fields) - id of the notification, title and notification text.

```c#
int id = 1;
string title = "Notification titile";
string body = "Notification body";

NotificationBuilder builder = new NotificationBuilder(id, title, body);
```

Then you can add extra options or edit the values of the existing using NotificationBuilder interface. All methods with description you can find in **NotificationBuilder.cs** file. 

E.g.
```c#
int id = 1;
string title = "Notification titile";
string body = "Notification body";

TimeSpan inteval = new TimeSpan(2, 0, 0); //2 hour interval

NotificationBuilder builder = new NotificationBuilder(id, title, body);
            builder.setTicker          ("New notification arrived!")
                   .setDefaults        (NotificationBuilder.DEFAULT_ALL)
                   .setAlertOnlyOnce   (true)
                   .setDelay           (10000)     // show notification in 10 seconds
                   .setRepeating       (true)
                   .setAutoCancel      (true)
                   .setInterval        (interval); // repeat notification every 2 hours
```

After notification has been built, you have to schedule it 

```c#
AndroidNotifications.scheduleNotification(builder.build());
```