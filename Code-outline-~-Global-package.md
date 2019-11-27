I tried to split the code into several parts. Here is a description of files contained in the global package.

## Global package

There's 2 activities. They both derive from `BaseActivity`. This `BaseActivity` checks for keyboard appearance and hides the Bottom Bar if the keyboard is open.

* **MainActivity**: where stuff happens. It registers the Top Bar and its menu, and the Bottom Navigation Bar and its menu (see **res -> menu**). The BottomNavigationBar uses the NavigationExtensions.kt to swap fragments and retain their state.
* **ParametersActivity**: where parameters are set. It uses and swaps fragments that contains parameters screens (see **res -> xml** folder). These parameters can modify the behaviour of the app.

There are small files here and there that serve different purposes:

* **Actions.kt**: it contains an enum that are the different actions that we can send to a Service. Note that usually, actions are not sent as objects of this enum, but rather as a String with their name. (not `Actions.PLAY` but `Actions.PLAY.name`). This is because these actions are sent by Intents, and Intents can carry along a String value that we set with `putExtra`, and that we can retrieve with `getExtraString`. This file also contains another structure to dictate what kind of behaviour the Async should have upon error (read on to know more about Async).
* **Async**: It contains a class Async that inherits from AsyncTask. Basically, I had to write a lot of AsyncTask, but they're very cumbersome to write, so I created that Async instead to ease up the way to write it. When you want to run an asynchronous task, you write two lambdas functions, say, `scrape` and `post`. Calling `Async(scrape, post)` will first run `scrape` in a background thread, and when it's done, it will pass its result to the lambda `post` that it will run in the application's main thread. Since a lot of async tasks are network-related, I set up a function to reset the state in case of error (hence the try-catch blocks and the default parameter `ActionOnError.RESET`). But if the lambdas that we run are not network-related, we don't want to reset the player state, so we can specify `ActionOnError.NOTIFY` instead.
* **Tickers.kt**: these are timers that are run periodically. `Tick` is to update the UI, `ApiFetchTick` is to fetch the API periodically when the player is stopped.
* **Values.kt**: there are some values that could be accessible from everywhere. In particular, these values are defined in Resource files, and needs a Context to be initialized. But sometimes we need these values where no context is available. So they're defined here, initialized from any entry points of the app where a Context exists (either an Activity, a Service or a BroadcastReceiver), and they can be used anywhere after initialization. Among them, there's `preferenceStore` which is the object holding the settings that we set in the ParametersActivity.

The app displays several notifications. I defined a `BaseNotification` object that contains a Notification and ways to create it, with features that should be common to all notifications : defining a Channel, a Priority, a Colour, an Icon, an Intent to launch when the user clicks on the Notification.

* **NowPlayingNotification**: it's the notification that inherits from BaseNotification and that is tied to the RadioService. A Foreground Service must be bound to a notification to run, and it's this notification. It has the design of a Media notification with icons, unless the Alarm is called ; in which case it gets a raw design with text buttons. It displays title, artists, etc.

* **RadioService**. It's BIG. It plays audio. The only way to send actions to the Service is to send an Intent to it. Intents are processed in the `onStartCommand` function. I tried to put delimiters in the file to help the understanding. 

* **BootBroadcastReceiver**: it's a BroadcastReceiver whose task is to: 1) schedule the alarm on boot if it has been set in the Parameters; 2) Receive the PLAY_OR_FALLBACK intent to initialize some objets and send an intent to the RadioService when the alarm rings.