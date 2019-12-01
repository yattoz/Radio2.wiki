This big package defines a tabbed pager in a mother-Fragment `SongFragment` that holds 4 children-fragments: 
- **QueueFragment** (package **songs/queuelp**)
- **LastPlayedFragment** (package **songs/queuelp**)
- **RequestFragment** (package **songs/request**)
- **FavoritesFragment** (package **songs/request**)

`QueueFragment `and `LastPlayedFragment` are so much similar they could have been a single fragment with different instantiation parameters, but I couldn't make it successful, and I got tired of it, so I just made two of them. They're neither very long nor complicated. They use `SongAdapter` to display a list of songs. There's not much to be said from these, they use observers to update their list.

`RequestFragment` and `FavoritesFragment` display a list of requestable songs. Both files inflate the same XML layout (see **res -> layout -> fragment_request.xml**). For the former, some buttons are hidden by default, and their visibility is set to VISIBILE for the latter. Both fragments use the same adapter `RequestSongAdapter` to display their list of requestable songs with a button on the right.

See more on the page for **songs/request** package.

