### Install

1. Import [this plugin](https://www.assetstore.unity3d.com/#!/content/45507) into your Unity project.
2. Check if you have **AndroidManifest.xml** in Assets/Plugins/Android folder.      
**If you don't** - add this manifest (https://yadi.sk/d/PIzCJa-jif8Zo) to _Assets/Plugins/Android_ folder.      
**If you do** - check if it contains UnityPlayerNativeActivity or the one that extends it.       
If you have UnityPlayerNativeActivity - you are good to go.      
If you have activity that extends **UnityPlayerNativeActivity**- set its full name (e.g. com.unity3d.player.UnityPlayerNativeActivity) in _Window->Ultimate Local Notifications -> Settings_   
 
![](https://s80f.storage.yandex.net/rdisk/2c21d73789390e984906ea618594ac78f7edb74210a100ca0e7c845a314f281d/inf/fM5fuwoWqaVBdsEGmw0XObS8y9udWravgAB4lGU8gE9j9GZCTOMfNT9cJZeTzn8Ti7LwA0HbfTnt6WA208BhNw%3D%3D?uid=0&filename=unityClassField.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&rtoken=08e1fe6a5f95643061fd349c4eb10243&force_default=no&ycrid=na-117956214439f66fdd4c42a18d18f85c-downloader10h&ts=529e4b75a67a5&s=fce78d907395223a9ca7a8cad11467d21751df584119ceb6107bda0aab7a0467&bp=/47/2/data-0.6:13365200476:10265)

If you don't have any - add this activity to your manifest:

```xml
<activity android:name="com.unity3d.player.UnityPlayerNativeActivity" android:label="@string/app_name">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
        <category android:name="android.intent.category.LEANBACK_LAUNCHER" />
    </intent-filter>
    <meta-data android:name="unityplayer.UnityActivity" android:value="true" />
    <meta-data android:name="unityplayer.ForwardNativeEventsToDalvik" android:value="false" />
</activity>
```
## Schedule simple notifications
**The package contains code samples in Assets/Area730/Notifications/Examples/Scripts folder.**

The notifications are created using **NotificationBuilder** class. Its constructor takes 3 arguments - id of the notification, title and notification text.

Next example example shows how to schedule the notification that will be shown immediately:
```c#
int id          = 1;
string title    = "Notification titile";
string body     = "Notification body";

NotificationBuilder builder = new NotificationBuilder(id, title, body);
AndroidNotifications.scheduleNotification(builder.build());
```
## Schedule delayed notifications
If you want to set delay - call builder.setDelay(int miliseconds) or builder.setDelay(System.TimeSpan delayTime). The next example shows how to create a notification that will be shown in one hour:

```c#
int id          = 1;
string title    = "Notification titile";
string body     = "Notification body";

// Show notification in one hour
TimeSpan delay  = new TimeSpan(1, 0, 0); 

NotificationBuilder builder = new NotificationBuilder(id, title, body);
builder.setDelay(delay);

AndroidNotifications.scheduleNotification(builder.build());
```
## Customization
NotificationBuilder allows you to set different parameters of your notification such as color, small icon, large icon, auto cancel, alert once, ticker, notification number, sound, vibration pattern, group, sort key and if the notification repeats every interval of time.    

**All methods with description you can find in NotificationBuilder.cs file.**    

Next example shows scheduling of the notification that will be shown in 15 minutes with ticker, default audio and vibration, with autocancel (if you click it - it will be removed from the list), and with red background color (background color is not supported on some Android versions, please refer to Android docs for more info)


```c#
int id          = 1;
string title    = "New notification";
string body     = "You have some unfinished business!";

// Show notification in one hour
TimeSpan delay  = new TimeSpan(0, 15, 0); 

NotificationBuilder builder = new NotificationBuilder(id, title, body);
builder
    .setTicker("New notification from your app!")
    .setDefaults(NotificationBuilder.DEFAULT_ALL)
    .setDelay(delay)
    .setAutoCancel(true)
    .setColor("#B30000");

AndroidNotifications.scheduleNotification(builder.build()
```

## Repeating notifications
To set repeating notification you should set notification as repeating **and set the time interval**.     
Next example shows scheduling of the notification that will be shown in 5 minutes and then shown every 10 minutes:   

```c#
int id              = 1;
string title        = "New repeating notification";
string body         = "You have some unfinished business!";

 // Show notification in 5 minutes
TimeSpan delay      = new TimeSpan(0, 5, 0);

// Show notification with 10 minute interval
TimeSpan interval   = new TimeSpan(0, 10, 0);

NotificationBuilder builder = new NotificationBuilder(id, title, body);
builder
    .setDelay(delay)
    .setRepeating(true)
    .setInterval(interval);

AndroidNotifications.scheduleNotification(builder.build());
```

## Settings icons
You can set custom icons for your notification. There are 2 types of icon - small and large. Small icon should be mask. And large icon can be regular one. Both icons should be located in _Assets/Plugins/Android/Notfications/res/drawable_ folder or one of the drawable folders (e.g. drawable-mdpi etc.). 

I suggest you use these icon generators for icons:    

1. [Small icon generator](http://romannurik.github.io/AndroidAssetStudio/icons-notification.html#source.space.trim=1&source.space.pad=0&name=ic_stat_example) - generate and download archive with your icons. Then just copy all drawable folders from the archive into _Assets/Plugins/Android/Notifications/res_ folder and set **the name of the icon without extension** as your small icon - **builder.setSmallIcon("myIcon")**      

2. [Large icon generator](http://romannurik.github.io/AndroidAssetStudio/icons-launcher.html#foreground.space.trim=1&foreground.space.pad=0&foreColor=607d8b%2C0&crop=0&backgroundShape=square&backColor=ffffff%2C100&effects=none) - generate and download archive with your icons. The archive will contain mipmap folders (mipmap-mdpi, mipmap-hdpi etc.). Copy the icons into corresponding **drawable** folders in _Assets/Plugins/Android/Notifications/res_ folder (icon from mipmap-hdpi into drawable-hdpi, mipmap-mdpi into drawable-mdpi etc.). Next, set **the name of the icon without extension** as your large icon - **builder.setLargeIcon("myLargeIcon")**  


### Cancelling notifications (both repeating and one-time)
To cancel the notification, simply call AndroidNotifications.cancelNotification(...).

e.g.
```c#
//cancel notification with id 7
AndroidNotifications.cancelNotification(7);
```

### Clearing shown notifications

To clear certain notification use AndroidNotifications.clear(int id).

```c#
// clear shown notification with id 7
AndroidNotifications.clear(7);
```

To clear all shown notifications use AndroidNotifications.clearAll().

```c#
// clear all shown notifications
AndroidNotifications.clearAll();
```

### Updating notifications
To update one-time or repeating notification, schedule a notification with updated data but with ID of the notification you want to update.

### Set notification icon background color
You can set notification icon background color using builder.setColor(string color) function. The color you pass must be in one of these formats: #RRGGBB or #AARRGGBB

```c#
// set background color to blue
builder.setColor("#00bfff");
```

### Showing android toast notfication

To show a toast notification use AndroidNotifications.showToast(string text).

e.g.
```c#
AndroidNotifications.showToast("Download completed");
```

### Modifying a plugin

Source code of the plugin is included in the package. You can easily extend it if you want. Java library is created with **AndroidStudio**. (you may also want to mofidy few paths in **build.gradle** file in **deleteOldJar** and **exportJar** tasks. Check comments in those tasks)

To export jar from AndroidStudio go to _Gradle Projects/Tasks/Other_ and run **exportJar** task.

![](https://leto38g.storage.yandex.net/rdisk/580b96448cdf24f9abeff58c7bf0e201c7e26e9a8f557454437c17e08cc2fc2a/inf/NrmVFPQmUZvTDCARrwOxLDpa_jcGAgeEchp_D31ZxZU10KgmjXkgBdT7nMbPEgrDhr4F1W1QPOY1v2JhNJEI8A==?uid=0&filename=2015-09-09%2017-07-33%20AndroidStudioProject%20-%20%5BD%20%20Projects%20Unity%205x%20Plugins%20Notifications%20AndroidStudioProject%5D%20-%20app%20-%20Androi.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&tknv=v2&rtoken=26f19a4f49b1c2f1effb1514ece443f7&force_default=no&ycrid=na-b6e2c047af9db67e61d5e9595be2bf21-downloader10g)

In Unity plugin is under Plugins/Android/Notifications folder. It is stored as android library project so manifest, resources and libraries are merged with other during building.    

To debug this plugin in AndroidStudio add **Area730Log** log tag to you logcat filter.

### Other
All classes are located in **Area730.Notifications** namespace    
    
Example scene with sample code is included in the package (_Assets/Area730/Notifications/Examples_)     

All classes' methods are well-commented    

### Notification editor
If you link the small or large notification icon it will be automatically copied into Assets/Plugins/Android/res/drawable folder. You will probably also need to generate different icon sizes. Use these tools to do it: [tools](http://romannurik.github.io/AndroidAssetStudio/index.html). Use notification tool to generate small icons. To generate large icons use Launcher icon generator. The archive will contain mipmap folders. Copy files from them to drawable folders (Assets/Plugins/Android/res/drawable-) - hdpi to hdpi, mdpi to mdpi and so on.

### Possible issues:
If you are using Unity5 - add this manifest (https://yadi.sk/d/PIzCJa-jif8Zo) to _Assets/Plugins/Android_ folder.
If it already contains a manifest - make sure it has **UnityNativeActivity** in it. 