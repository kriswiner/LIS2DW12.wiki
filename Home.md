**Wake-on-motion for ultra-low-power portable/wearable devices**

By Kris Winer, Tlera Corporation
October 1, 2021

Motion detection via low-cost MEMs sensors has many applications including navigation and absolute orientation estimation, presence detection, and vibrational analysis to name a few. We are all familiar with functions embedded in our smart phones like compass, landscape/portrait orientation detect (changes the display orientation) and free-fall detect (turns off the smartphone when dropped to minimize damage to the electronics). These are all made possible by inexpensive MEMs sensors embedded in every smart device. There is one other smart device feature everyone uses but not everyone knows in detail how it works: wake-on-motion.  

The rationale behind wake-on-motion functionality should be obvious. Smart devices run on batteries. In order to maximize time between battery charging it is desirable for the device to remain in a low-power state whenever it is not actively being used. As long as the device is in motion, the rationale goes, the user is probably actively using it. If the device sits "motionless" for long enough, the assumption is made that the user is doing something else and the smart device can safely power down until needed.  The sensitivity to motion is usually accomplished by using an accelerometer that detects motion above an acceleration threshold for wake/sleep transitions and a timer to determine when motion has stopped and/or started. For smart phones, there are additional use cues including device orientation, light level, _etc._ to determine if the phone is simply in someone's pocket (not in active use) even though the device might be moving through programmed motion thresholds. So practically, how does wake-on-motion work?

For the simplest use case, we will assume that we are interested in a battery-powered (wearable or portable) device


