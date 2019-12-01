Truth to be told, this was a mistake.

It's a full-blown foreground service that fetches the API regularly to inform the user from potential streamer change. It hasn't been extensively tested, it uses the AlarmManager (in the file **streamerMonitorExtension.kt**) to circumvent the Android API limitation for background work (scheduled background work cannot be triggered at a higher rate than every 15 minutes and is imprecise). 

Please, if your phone uses Google Play services, use Twitter Push Notifications instead.