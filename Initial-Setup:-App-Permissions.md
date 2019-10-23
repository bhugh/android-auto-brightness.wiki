## PERMISSIONS REQUESTED AND NEEDED

* **Modifying System Settings** - the brightness level is considered a "system setting". So the "modify system settings" permission is necessary for the core function of the app.

* **Storage** - needed to save & retrieve settings. If your settings are not being retained from session to session, check that this permission is enabled.

* **Calendar** - this permission is not actually needed for app function. So just don't grant this permission.

Why is the permission listed when it is not really needed or used? Here is the wonky detailed explanation: > _This app is made with Tasker, and the app uses a Tasker function that could request calendar access. So Tasker auto-includes the read/write Calendar permission and, unfortunately, the app author cannot remove the request for this permission. However, Display Brightness does not actually access the Calendar and you don't need to give it this permission at all. It will never actively ask for this permission but you will see it listed if you view the app in Android Settings._

## HOW TO SET PERMISSIONS
When you first install Simple Auto Brightness, some notifications should appear on your device, asking you to set the needed permissions.  You may need to swipe down from the top of your screen to make notifications appears.

**If you don't see the notifications on your device**:
1. Start Simple Auto Brightness by tapping the app icon
1. Then tap "Settings" and "Check Permissions".  
1. This should make the notifications appear
1. Tap the notification to display it, then tap again to grant the permission. When you tap the second time it should take you directly to the permissions setting within Android Settings.
1. Then tap to enable the permission

Repeat this process for each permission requested

## I CAN'T FIGURE OUT HOW TO SET THE PERMISSIONS USING NOTIFICATIONS
1. Open your Android Device Settings
2. Tap "Appsand Notifications"
3. Look for "Simple Auto Brightness"
4. Under "Notifications" you will find the "Storage" permission
5. Under "Advanced" you will find the "Modify System Settings" permission

Exact details for accomplishing this may vary by Android version and specific device.