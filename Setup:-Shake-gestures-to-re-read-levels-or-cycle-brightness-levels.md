On the settings page, you can choose three possible functions for the shake gesture:

* **Re-read:** Re-read the sensors and recalculate brightness settings at the currently set levels (default)
* **Change:** Cycle through low-medium-high brightness levels
* **[Off]**

With the shake gesture, you can usually solve too bright or too dim screen problems with a quick shake.

<img src=https://user-images.githubusercontent.com/2321668/67157127-6fe59a80-f2ed-11e9-9391-9ad86f36d438.png width=80>

## Shake details: How to shake, how to select a shake function

_To activate the shake gesture,_ just hold the device in your hand and shake it a few times, as though shaking someone's hand.

_To select a Shake function on the Settings Page,_ just tap the current Shake setting and a list of the three options will pop up.

## Shake Re-read: Shake to Re-read brightness level

This is the default setting and the setting I prefer.

When you shake the device, it will simply re-read the current ambient light level and make any adjustments to screen brightness necessary according to your current brightness level settings.

### TIP: Aim and shake

**If the screen is too dark, aim the device at a light source and shake it.**  Even a better-lit end of the room, a computer monitor, the daytime sky or clouds, qualifies as a "light source".

**If the screen is too light, aim it at a dark area and shake.**  A shadow or shaded area works fine. Often I'll just turn the device towards my lap or towards the ground and shake it.

Ambient light sensors tend to be quite directional.  They usually face out from the screen towards the user--aimed more or less like the selfie camera.  So anything in that line of sight affects the light levels a lot--and anything out of it affects them not at all.

### TIP: Choose a slower update speed

If your update speed is frequent, you will find tricks like dimming the screen by aiming at at dark area and shaking doesn't work very well--because the frequent auto-brightness updates will shift brightness levels back quickly to where the ambient light sensor thinks they should be.

But if you [set the update frequency](https://github.com/bhugh/android-auto-brightness/wiki/Setup:-Update-frequency,-min-and-max-brightness) to, say, 60, 120, or even 300 seconds, then the light levels will only slowly return to their previous levels.

The brightness algorithm implements smoothing, so it will only gradually move from any given level. If the [update frequency](https://github.com/bhugh/android-auto-brightness/wiki/Setup:-Update-frequency,-min-and-max-brightness) is slow, it will stay at the level you put it at for quite some time.

## Shake Change: Shake to cycle among low-medium-high brightness levels

If you have selected this option, each time you shake you will cycle between low, medium, and high brightness.

This corresponds to opening the app and tapping the slider near the low end, in the middle, and near the high end.

This is handy because you can simply shake the device a time or two and--usually--arrive at a brightness level that is good enough.

### ISSUE: Shake gesture is quite sensitive

I have turned the shake detection levels as low as possible, but on my devices I still find the shake happens quite a bit when I didn't intend it. Sensitivity may vary considerably by device.

One reason I prefer the "shake to re-read" option is if inadvertent shakes happen, they just make the device update brightness a little more often, which doesn't hurt anything. Whereas with the the _Change_ shake gesture, I'll often find the device on high brightness when I set it on low, for example. Of course, it's easy to remedy this with another shake.

## Shake [OFF]: Disable shake action

If you choose the [OFF] setting the shake gesture will be disabled.




