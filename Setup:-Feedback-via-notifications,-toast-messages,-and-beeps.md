When first setting up Simple Auto Brightness, it can be very helpful to have frequent feedback about what ambient light levels are detected, what screen brightness levels are in place, and how often Simple Auto Brightness is updating the levels.

You can adjust all of these feedback systems on the Settings page:

![sab-settings-screen-notifications-toast-beeps](https://user-images.githubusercontent.com/2321668/67154899-14091a80-f2c9-11e9-8ad4-6c5073aa89a9.png  =75x)

## Notifications
When notifications are selected, a notification will pop up whenever the screen brightness level is changed.

Notifications appear at the top of your screen.  They can be read later by swiping down from the top of your screen.

Note that it is possible for users to turn notifications off for an app or for certain categories of notifications.  If you have disabled all notifications for Simple Auto Brightness, or if you have disabled the notification category "Display Brightness - brightness change alert" then you won't see the notifications!

Go to Android Settings/Apps/Simple Auto Brightness/Notifications to view or change your notifications settings for this app.

Brightness Change Alert Notifications look like this:

> Ambient Light Level: 2304
> Screen Brightness: 135

(See below for an explanation of Ambient Light Level & Screen Brightness.)

Note that the notification will display _only if the screen's brightness level was changed_. If the SAB runs but finds no change in the brightness level was needed, it simply exits the routine.  No display or notification is given in this case.

## Toast Messages

Toast messages are the small information messages that pop on on the bottom of your screen and disappear after a few seconds.  They are generally less intrusive than notifications.

Toast messages have the same information as notifications but in an abbreviated format:

>Scr: 135 Amb: 2304

(See below for an explanation of Ambient Light Level & Screen Brightness.)

Generally I turn Toast Messages on until I am satisfied with my settings.  When I'm satisfied and everything is working well, I turn them off.

## Beeps

If you turn beeps on, you will get audible feedback when brightness levels change automatically, when you change them manually, and when you change settings on the Settings page.

The beeps are--by design!--quite soft, so you may need to be quite close to your device, or use headphones, to hear them clearly.  

Note that there are high, medium, and low beeps which are used to indicate high, medium and low brightness settings in some situations--such as when using the shake gesture to cycle among low, medium, and high brightness settings.

Like Toast Messages, I generally turn beeps on when first calibrating a device, but then turn them off as soon as possible.

## About Ambient Light Level and Screen Brightness Level

### Ambient Light Level

Ambient light level is from your device's ambient light detector.  The values range 0-32767.  

This value ha a [logarithmic scale](https://en.wikipedia.org/wiki/Logarithmic_scale)--meaning that small changes on the low end of the range are very, very meaningful.  Whereas very large changes at the top end of the range are nearly meaningless.

Just for example, on the low end, the difference between a value of 15 and 200 is quite large.  Whereas on the high end, the difference between a value of 20,000 and 32,000 can barely be discerned.

### Screen Brightness Level

Screen brightness ranges from 0 to 255.

On most devices, a value of 0 gives a completely black screen.  On some devices, levels lower than 25, 20, 15, 10, or 5 will give an unreadably black screen.

Like the Ambient light level, the Screen Brightness Level is a logarithmic type scale. 

Again that means that the difference between values of 0, 1, 2, and (say) 10 are very, very noticeable and large.  By contrast, there is a barely noticeable difference between screen brightness (say) 200 and 255.

### Relation between Ambient Light and Screen Brightness Levels

Though both Ambient Light and Screen Brightness Levels are logarithmic type values, unfortunately converting ambient light to screen brightness is not as simple as scaling Ambient Light Level to Screen Brightness Level and there you go.

Simple Auto Brightness currently uses a formula similar to f(x)=x^-4, with many adjustments added to it, to convert between the two light levels.

It is worth remembering that converting directly from ambient light levels to screen brightness is an inherently flawed method--even given perfect sensors and perfect control over screen brightness.  The simple reason is that ambient light sensor detect light from one direction only--not necessarily the direction you are looking.  It can't take into consideration glare or backlighting. It doesn't take into consideration screen contents--there is a lot of difference between a pure white screen and a nearly black screen, even at the same screen brightness level.

Google tries to solve this difficult but ultimately unsolvable problem using advanced machine learning.

I prefer to just pull up the brightness and adjust it a little every once in a while.

Machine learning can guess what I might like--and maybe get it right some of the time. But I always know what I like.

