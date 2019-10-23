## PERMISSIONS REQUESTED AND NEEDED

* **Modifying System Settings** - the brightness level is considered a "system setting". So the "modify system settings" permission is necessary for the core function of the app.

* **Storage** - needed to save & retrieve settings. If your settings are not being retained from session to session, check that this permission is enabled.

* **Calendar** - this permission is listed on the Android settings page for the app, but never actively used by the app or actively requested. Do not grant this permission - it is not needed. See below for the complete wonk details on this.

## GETTING STARTED WITH THE APP: HOW TO SET PERMISSIONS
When you first install Simple Auto Brightness, you will see the welcome screen and some popups will appear on your device, asking you to set the needed permissions.  

If the setup and permissions didn't work properly when you first started the app, you can try again by going to the Settings Page and click button Check Permissions:

<img src=https://user-images.githubusercontent.com/2321668/67358281-88d89080-f525-11e9-9d4c-24a03942b89d.png width=50%>

## I CAN'T FIGURE OUT HOW TO SET THE PERMISSIONS USING NOTIFICATIONS

## Why is the Access Calendar permission listed when it is not needed or used by the app?

Here is the wonky detailed explanation about the Calendar Permissions issue: 

_This app is made with Tasker, and the app uses a Tasker function that **could** request calendar access. So, in order to prevent malfunctions and problems, Tasker auto-includes the read/write Calendar permission on the list of possibly required permissions, along with all the others.   

Unfortunately, the app author cannot remove the request for this permission. However, Display Brightness does not actually access the Calendar and you don't need to give it this permission at all. Simple Auto Brightness will never actively ask for this permission but you will see it listed if you view the app in Android Settings. As long as you do not grant this permission, the app cannot access your calendar._


