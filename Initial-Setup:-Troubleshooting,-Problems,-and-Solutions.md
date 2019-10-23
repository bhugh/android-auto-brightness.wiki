Here are some issues with [initial setup](https://github.com/bhugh/android-auto-brightness/wiki/Initial-Setup:-Overview-&-Commonly-Asked-Questions) of Simple Auto Brightness, along with solutions.

# 1. The app gets stuck while granting permissions

Sometimes the app gets stuck on the Welcome Screen while working to grant permissions.  Perhaps it sent you to an Android Permissions Screen and when you came back to the app, the Welcome Screen was gone and that app wouldn't respond when you restarted it.

This happens very occasionally and we are not certain of the cause.  

However the solutions is simple: **Force Close Simple Auto Brightness and try again**.

Steps:

1. To got Android Settings/Apps
2. Find Simple Auto Brightness
3. Press the **Force Stop** button
<img src=https://user-images.githubusercontent.com/2321668/67374195-73c02980-f546-11e9-9ce5-947327937f32.png width=40%>
4. Re-start Simple Auto Brightness

Usually that one Force Stop and re-start solves the problem permanently.

This problem happens more often with older versions of Android--5.0 or 5.1.  See more information below.

# 2. I'm using Android 5.0 or 5.1

Granting the "Modify System Settings" permission in Android 5.0/5.1 is different and more complex than in later Android versions.

The app has a procedure for accomplishing this built into the Welcome Screen.  That may work for you.

If it doesn't, please grant the Modify Settings permission manually:

1. Open Android Settings, tap on Apps, and then press the cog symbol in the header of the Apps screen:

<img src=https://user-images.githubusercontent.com/2321668/67365050-7581f100-f536-11e9-957e-8150e5fc1791.jpg width=35%>

2. Under _Advanced_, tap "Modify System Settings":

<img src=https://user-images.githubusercontent.com/2321668/67365157-af52f780-f536-11e9-9e81-9010da173871.jpg width=35%>

3. Look for _Simple Auto Brightness_ and enable the permission

   * Search Android Settings for "Modify System Settings" then look for app "Simple Auto Brightness" and grant the permission