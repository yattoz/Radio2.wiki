# Code outline - playerstore package

This package contains 2 files.

* Song: it defines the object to store informations about songs. To simplify writing and debugging, I defined an equals method and a toString method. The rest is rather straightforward.
* PlayerStore: it's the object that contains all informations about playback state.

By convention, I access Singleton objects with a feature from Kotlin called "Companion Object", and I always call this companion object "instance". It's the case for PlayerStore, but also Requestor (see **ui -> songs -> request -> Requestor**), RadioAlarm and RadioSleep (see **alarm -> RadioAlarm, RadioSleep**), and WorkerStore (see **streamerMonitorService -> WorkerStore**).

PlayerStore keeps track of everything related to playback, including queue and last played songs. Most of its fields are MutableLiveData, which are a type of object allowing for an Observer pattern that is used throughout the whole project. It is very frequent that we need to take action depending on a data change, be it the streamer name, the song name, or the current time.