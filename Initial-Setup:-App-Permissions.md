## PERMISSIONS REQUESTED AND NEEDED

* **Modifying System Settings** - the brightness level is considered a "system setting". So the "modify system settings" permission is necessary for the core function of the app.

* **Storage** - needed to save & retrieve settings. If your settings are not being retained from session to session, check that this permission is enabled.

* **Calendar** - this permission is listed on the Android settings page for the app, but never actively used by the app or actively requested. **Do not grant this permission - it is not needed.** See below for the complete wonk details on this.

## GETTING STARTED WITH THE APP: HOW TO SET PERMISSIONS
When you first install Simple Auto Brightness, you will see the welcome screen and some popups will appear on your device, asking you to set the needed permissions.  

<img src=https://user-images.githubusercontent.com/2321668/67359998-6bf28c00-f52a-11e9-90b5-809621f6b42d.png width=50%>

If you would like detailed step-by-step instructions and screenshots, visit the Step-by-Step Initial Setup Page.

### Why is initial app setup so complicated?

Initial setup seems a bit detailed, with many steps the user must take.  This it is because Android is now requiring users to give manual permission for certain permissions--permissions needed by Simple Auto Brightness for it basic functionality.

Also, Android requires apps that run continuously (which Simple Auto Brightness _must_ do in order to regularly monitor screen brightness) to keep certain notifications active as long as the app is running.  If the notifications are not active, the app may be killed.

The user can manually disable those notifications if they are not wanted--most users consider them an annoyance--but the app cannot do it.

Best it can do is take you to the Android settings page for the app, where you can make the changes. _Tap "Check Permissions" on the Settings Page to do that._

### How will I know if permissions have not been properly set up?

* If the **Modify System Settings** permission isn't set up, you will see no changes in screen brightness happen.

* If the **Storage** permission isn't set up, app settings won't be saved & restored when the app reboots.

If either of those things happens, you can try setting up permissions again. Go the _Settings Page_ and click button _Check Permissions_:

<img src=https://user-images.githubusercontent.com/2321668/67358281-88d89080-f525-11e9-9d4c-24a03942b89d.png width=50%>

## WONKY DETAILED EXPLANATION ABOUT CALENDAR PERMISSION ISSUE

Why is the Access Calendar permission listed when it is not needed or used by the app?

<img src=https://user-images.githubusercontent.com/2321668/67361287-c4775880-f52d-11e9-8b2e-9246ac39ed23.png width=50%>

Here is the wonky detailed explanation: 

> This app is made with Tasker, and the app uses a very, very common Tasker function that **could** request calendar access. So, in order to prevent malfunctions and problems, Tasker auto-includes the read/write Calendar permission on the list of possibly required permissions, along with all the others.   

> Unfortunately, the app author cannot remove the permission from this list.

> However, Display Brightness does not actually access the Calendar and you don't need to give it this permission at all. Simple Auto Brightness will never actively ask for this permission but you will see it listed if you view the app in Android Settings. As long as you do not grant this permission, the app cannot access your calendar.

> **Background:** Under recent versions of Android, a list of permissions is included with the app.  But permission is not actually granted until the app actively begins to use the permission.  At that point, the user is prompted to grant or deny the permission.

> You can tell whether the app actually tries to use the permissions listed, because when it does the system will prompt you to grant or deny that permission.

> The author of Tasker has calculated that it is better to include the permission request in all cases, because there is the possibility that some apps made with Tasker will indeed need the permission.  And if the permission is not included on the initial request list, then those apps will malfunction.  This would be bad.

> On the other hand, if the app never uses the permission--as Simple Auto Brightness does not--then it will never be actively requested and no harm done.  

> The fact that a permission is even listed, however, makes many astute users to ask, Why?

> So there is the explanation for this app.  Not needed, never used, but can't be disabled by the app author until the Tasker author makes some changes.

Whew, that was a long one . . . 


