There are 2 files in the **alarm** package.

**RadioAlarm**: it contains functions to:
- Set the alarm
- cancel the alarm
- find the next alarm
- and snooze the alarm.

To set an alarm, it uses `AlarmManagerCompat.setAlarmClock` to provide a single interface to all supported Android versions. The Alarm set this way has 2 intents: `alarmIntent` is the one triggered at the alarm time, `showIntent` is the intent triggered when the user clicks on the alarm time, in the bottom-left part of the notification panel of Android. This `showIntent` opens the Alarm parameters, to let the user review and, or modify the alarm.

The principle of this alarm setter is that, when you toggle it, or when you change the date, or when you boot up your phone (if it's toggled on), the `findNextAlarm()` will check the hour and the days ticked in the parameters to find when the next alarm will be. Every time the alarm rings, it will *also* schedule the next alarm to ring. The alarm day and time is always indicated in the Parameters, to make sure that it's what the user expects.

**RadioSleep**: this part configures the sleep timer feature. It contains functions to:
- set the Sleep timer
- cancel the sleep timer

When the timer is on, its countdown value appears on the Now Playing screen, in red. Intents are scheduled with `AlarmManagerCompat.setExactAndAllowWhileIdle`, again for compatibility. It's "Exact" (meaning we want it at the exact time we specify it), and "AllowWhileIdle" since Android postpones Alarms if the device is idle otherwise. There are 2 intents, `sleepIntent` to tell the app to close, and `fadeOutIntent` that is scheduled 1 minute before `sleepIntent`, to make the volume gradually decrease during the last minute of the sleep.

In both files, Intents are defined in the class as class fields, so that they can be remembered and cancelled if the user cancels something (be it alarm or sleep).

You can notice that in both files, functions have "**forced**" parameters (like `isForced: Boolean = false` or `forceDays: Set<Strings>? = null`). To know more about these, and why these "forced" parameters are here, [have a look at the Parameters page](https://github.com/yattoz/Radio2/wiki/Code-outline-~-preferences-package).