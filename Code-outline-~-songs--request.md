In the **songs/request** package there are:

* **RequestFragment**: it displays a list with `RequestSongAdatper` of songs with a button to push to request
* **FavoritesFragment**: same, with favorites

Both use the same XML fragment for the fragment, and both use `RequestSongAdapter` to display their songs.

* **Requestor**: it's the class where all functions to fetch the API for songs when the user makes a research, and for favorites too. The request function is, of course, the same. Most of the code has been copied from the original R/a/dio app, cleaned up, and re-written in Kotlin. For the favorites, I simply fetch the JSON file from the website. This file doesn't tell which songs are requestables and which are not, but I re-implemented the cooldown calculator to calculate it with the data at disposal.
* **RequestResponse**: I made this object to store the responses from the API when the user makes a search. I thought it could be convenient.
* **CooldownCalculator.kt**: here there is a re-implementation of the cooldown calculator user on the website. It's a rewrite in Kotlin from the calculator that was in PHP (obviously, for the website). It is necessary to calculate whether a song in the favorites is requestable or not.

