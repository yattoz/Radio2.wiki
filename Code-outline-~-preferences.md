This packages features all the fragments used to display and set the preferences. All of them follow roughly the same scheme:
- they inflate their XML file (see **res -> xml**)
- they define listeners on property change
- when something changes, sometimes it has to trigger some actions, like setting the alarm for example.

An important point to notice is that within the property change listener, the global Preferences does not have updated its value for the preference changed. To summarize, if the alarm is set to 8:00 and you set it to 9:00, within the listener the property still has 8:00, and only the parameter `newValue` specified in the listener has the new value of 9:00. This is why functions in `RadioAlarm` or `RadioSleep` have parameters to "force" new values without using the ones from the default shared preferences (that have not been updated yet).

Outside of this, nothing very special in these preferences.