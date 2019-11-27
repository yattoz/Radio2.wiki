# Code outline - playerstore package

This package contains 2 files.

* Song: it defines the object to store informations about songs. To simplify writing and debugging, I defined an equals method and a toString method. The rest is rather straightforward.
* PlayerStore: it's the object that contains all informations about playback state.

By convention, I access Singleton objects with a feature from Kotlin called "Companion Object", and I always call this companion object "instance". It's the case for PlayerStore, but also Requestor (see **ui -> songs -> request -> Requestor**), RadioAlarm and RadioSleep (see **alarm -> RadioAlarm, RadioSleep**), and WorkerStore (see **streamerMonitorService -> WorkerStore**).

PlayerStore keeps track of everything related to playback, including queue and last played songs. Most of its fields are MutableLiveData, which are a type of object allowing for an Observer pattern that is used throughout the whole project. It is very frequent that we need to take action depending on a data change, be it the streamer name, the song name, or the current time.

For the ease of 
From top to bottom, there is:

* All the data fields (names are self-explanatory for most of them). To add more precision on some unexpected fields:
  - **queue** and **lp** (for last played) are ArrayLists. They're not fixed length, even though the R/a/dio API only provides 5 for both of them. This allows to pop / push them when a song changes.
  - there's **currentSong** and **currentSongBackup** to check when a song actually changes (the "backup" is a copy of the current song).
  - **isPlaying** doesn't exactly provide the information whether the player is actually playing, but it's the value that gets updated when the user clicks on the Play/Pause button in the Now Playing screen. Actual playback state is provided by **playbackState**.
  - **latencyCompensator** is a value that compensates the important lag between ICY metadata update and API update. It is set only after 2 songs have been played. It fixes the progress bar display and thanks to this value, we can also estimate when to fetch the last song in the queue. (read on to learn more)
* **init { }** block, it's basically what you put in your constructor for regular Java
* **updateApi(resMain: JSONObject, isCompensatingLatency : Boolean = false)**: it updates the fields with the result of an API fetch. 
* **scrape** is a lambda that requests the API and store its result as String.
* **initApi()** calls an **Async(scrape, post)** ([see Async in Global Package](https://github.com/yattoz/Radio2/wiki/Code-outline-~-Global-package)), where the "post" lambda is updating queue and lp (clears queue, fills lp if not empty).
* **fetchApi(isCompensatingLatency: Boolean = false)**: calls an  [**Async(scrape, post)**](https://github.com/yattoz/Radio2/wiki/Code-outline-~-Global-package) where "scrape" fetches the JSON and "post" updates the API.

After this, we have queue and lp functions. They are called by an Observer in RadioService that monitor the values of **currentSong.startTime** and checks if it's different from **currentSongBackup.startTime**.

* **updateLp()**: pushes the currentSongBackup (it's the one that just finished, since the startTime has changed) in the lp ArrayList, and updates currentSongBackup. As simple as that.
* **updateQueue()**: if there are songs in the queue, pop the first, then fetch the API to fill up the queue with the new "last song of the queue" with **fetchLastRequest()**. If the queue is empty but PlayerStore is initialized (meaning there's a streamer up), only run **fetchLastRequest()** that will check if it's a streamer, so if we need to fill the queue or not.
* **fetchLastRequest()**: OK this function is a bit tricky.
**fetchLastRequest()** is a function that launches an  [**Async(sleepScrape, post)**](https://github.com/yattoz/Radio2/wiki/Code-outline-~-Global-package), where "sleepScrape" waits for some seconds and fetches the API, and "post" calls a function **postFun()** that checks the result of the API before filling the queue. The problem with R/a/dio API is that sometimes it gets updated slower than expected. So if the last song of the API fetch is also the last song of the current queue, we have to retry the fetch a bit later. This is why in the **postFun()** function, there's a recursive call to [**Async(sleepScrape, post)**](https://github.com/yattoz/Radio2/wiki/Code-outline-~-Global-package).
* **extractSong(songJSON: JSONObject)**: creates a Song object out of a JSON object representation.

Finally, there's some functions related to the streamer picture.
* **initPicture(c: Context)**: it sets a default image for the streamerPicture
* **fetchPicture(fileUrl: String)**: it launches an [**Async(scrape, post)**](https://github.com/yattoz/Radio2/wiki/Code-outline-~-Global-package) to fetch the picture then set it.

At the bottom, you can see the companion object.