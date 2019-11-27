The **ui** package contains Fragments, ViewModels and Adapters to display stuff.
I use practically nothing of ViewModels because their way to retain state is kinda weird and I couldn't make them work in a straightforward and understandable way. Also, in several cases data should be accessed from different parts of the project, so I preferred to store it in a separate place usually (like the [**PlayerStore**](https://github.com/yattoz/Radio2/wiki/Code-outline-~-playerstore).

There is:
- **chat**: has a fragment to display the WebView with KiwiIRC. It's very straightforward, simple and short.
- **news**: has a fragment to display the news (see **res -> layout -> fragment_news**). It uses an **Async(scrape, post)** (in the ViewModel) to fetch stuff, and an Adapter to map the data to a list of small Fragments (see **res -> layout -> news_view**) to display in the bigger NewsFragment.
- **nowplaying**: has a fragment to display Now Playing screen. It's basically *a lot of Observers*, and some code to check the screen ratio to adapt the Fragment. It will need its own explanation page.
- **songs** is a big fragment that packs 4 fragments in a tabbed layout: Queue, LastPlayed (both in **queuelp**), Request and Favorites (both in **request**). They will need their own explanatory pages.