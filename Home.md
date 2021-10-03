**Wake-on-motion for ultra-low-power portable/wearable devices**

By Kris Winer, Tlera Corporation
October 1, 2021

Motion detection via low-cost MEMs sensors has many applications including navigation and absolute orientation estimation, presence detection, and vibrational analysis to name a few. We are all familiar with functions embedded in our smart phones like compass, landscape/portrait orientation detect (changes the display orientation) and free-fall detect (turns off the smartphone when dropped to minimize damage to the electronics). These are all made possible by inexpensive MEMs sensors embedded in every smart device. There is one other smart device feature everyone uses but not everyone knows in detail how it works: wake-on-motion.  

The rationale behind wake-on-motion functionality should be obvious. Smart devices run on batteries. In order to maximize time between battery charging it is desirable for the device to remain in a low-power state whenever it is not actively being used. As long as the device is in motion, the rationale goes, the user is probably actively using it. If the device sits "motionless" for long enough, the assumption is made that the user is doing something else and the smart device can safely power down until needed.  The sensitivity to motion is usually accomplished by using an accelerometer that detects motion above an acceleration threshold for wake/sleep transitions and a timer to determine when motion has stopped and/or started. For smart phones, there are additional use cues including device orientation, light level, _etc._ to determine if the phone is simply in someone's pocket (not in active use) even though the device might be moving through programmed motion thresholds. So practically, how does wake-on-motion work?

For the simplest use case, we will assume that we are interested in a battery-powered (wearable or portable) device. Let's further assume that the device has a low power host MCU like the [STM32L432](https://www.st.com/en/microcontrollers-microprocessors/stm32l432kc.html), which manages several slave sensors and a slave radio modem. We have designed dozens of different devices with [this](https://hackaday.io/project/19649-stm32l4-sensor-tile) same basic architecture. The [STM32L432](https://www.tindie.com/products/tleracorp/ladybug-stm32l432-development-board/) is an excellent choice for small wearable devices since it is only 5 mm x 5 mm, has enough GPIOs and serial peripherals to manage several slave sensors and a radio, has an excellent memory- and power-efficient Arduino [core](https://github.com/GrumpyOldPizza/arduino-STM32L4), and uses just 1.65 uA in STOP mode with RTC and full memory retention. The well-written Arduino core closes gaps and cures race conditions typical of the ST HAL, and works around all errata allowing sophisticated device firmware to be built quickly with just a few hundred lines of C++ for easier maintenance, extensibility and portability.

![Spectrometer](https://user-images.githubusercontent.com/6698410/135774842-2fe044e8-65ad-4f49-aec0-de81fb85419f.jpg)
_AS7265X spectrometer using STM32L432 host and BMA400 as wake-on-motion watchdog accelerometer._

Standard practice for ultra-low-power applications is to manage all sensors and slave devices through one or more interrupts. The interrupt handlers are designed to do just one thing: set a Boolean flag, which avoids timing collisions no matter how many devices are present. Then the main loop simply checks for any flags that are true, resets them to false and then manages that device: reads and processes data, stores data to memory device (SD card or flash), or sends a message via radio, etc. The main loop ends with a call to put the STM32L432 into STOP mode. This way, unless the host MCU is actively responding to a sensor data ready or timer interrupt, _etc_ it waits in its lowest power state. Furthermore, it is usually possible to run portable/wearable applications at 4 MHz MCU clock speed so that even when the STM32L432 is actively managing the device, it is using much less power than at the full 80 MHz clock speed.

It is often the case that we want minimize power usage in portable/wearable devices even further. And we would use the same method described as wake-on-motion for smart phones.  When the device is "motionless" the MCU will suspend or disable radios and sensors, detach interrupts, enter STOP or STANDBY power modes and wait for a "wakeup" signal to resume operations.  In practice, we use a "watchdog" accelerometer for this purpose. It alone remains "awake" with an interrupt that alerts the host to motion in STOP mode or wakes the host from STANDBY mode. In fact, we usually use an accelerometer with two separate interrupts; one for wake-on-motion and one for sleep-on-no-motion functionality. 

We have been using the [BMA400](https://www.bosch-sensortec.com/products/motion-sensors/accelerometers/bma400/) for the last few years for this purpose. Unique among available accelerometers until recently, the BMA400 has a low-power mode that runs at 25 Hz sample rate and uses just 800 nA. When the BMA400 detects motion above a user-programmable threshold, it sends a "wake" interrupt to the host. Similarly, when the motion persists below the threshold for a user-programmable duration, the BMA400 sends a "sleep" interrupt to the host. The BMA400 is currently out of production and all but unavailable. Fortunately, there are at least two promising replacement candidates currently available: the [MC3635](https://mcubemems.com/product/mc3635-3-axis-accelerometer/) and the [LIS2DW12](https://www.st.com/en/mems-and-sensors/lis2dw12.html).

We have evaluated both these replacement candidates (see [MC3635](https://github.com/kriswiner/MC3635) and [LIS2DW12](https://github.com/kriswiner/LIS2DW12)). The MC3635 offers a "sniff" mode which allows "wake-on-motion" functionality at a cost of just 0.3 uA at 7 Hz sample rate. The MC3635 works as advertised. However, we prefer the LIS2DW12 for three reasons: 1) the LIS2DW12 has two interrupts and the MC3635 only one, 2) the LIS2DW12 documentation is better and, therefore, the LIS2DW12 is easier to use, and 3) the LIS2DW12 has "stationary" mode. So we will limit further discussion to how to use the LIS2DW12 and why "stationary" mode is so useful.

Like most MEMs accelerometers, the LIS2DW12 offers embedded activity/inactivity detect functionality. This is activated in the LIS2DW12 by enabling sleep detect (setting bit 6 in register LIS2DW12_WAKE_UP_THS), setting a wake threshold (31.25 mg resolution at 2 g full scale), and setting activity/inactivity times in register LIS2DW12_WAKE_UP_DUR as follows:

`      
      // enable sleep detect (bit 6), set wake threshold 1 LSB = 1/64 of full scale

      _i2c_bus->writeByte(LIS2DW12_ADDRESS, LIS2DW12_WAKE_UP_THS, 0x40 | 0x02); //  62.5 mg threshold for wake on any axis, n x 31.25 mgs at 2 g FS

      // wake-up from sleep duration (bits 5-6) * n/odr, at 25 Hz max is 4/25 = 0.16 s
      // inactivity delay before sleep (bits 0 - 3) 512*n/odr, at 25 Hz, 0 is 0.64 s, 1 is 20.5 s, max is 327 sec

      _i2c_bus->writeByte(LIS2DW12_ADDRESS, LIS2DW12_WAKE_UP_DUR, 0x40 | 0x01);  // set inactivity delay before sleep to 20.5 s at 25 Hz odr
`

You can see the full sketch and further details [here](https://github.com/kriswiner/LIS2DW12/tree/main/LIS2DW12_SleepWake_Ladybug).


