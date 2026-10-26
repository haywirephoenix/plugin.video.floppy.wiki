Use **Search** in the add-on, or point your skin's search at one of these paths:

| Search | Path (the skin appends the search term) |
|---|---|
| Movies and shows | `plugin://plugin.video.floppy/?action=search&media_type=both&widget=1&query=` |
| Movies | `plugin://plugin.video.floppy/?action=search&media_type=movie&widget=1&query=` |
| Shows | `plugin://plugin.video.floppy/?action=search&media_type=tv&widget=1&query=` |
| Collections | `plugin://plugin.video.floppy/?action=search&media_type=collection&widget=1&query=` |
| People | `plugin://plugin.video.floppy/?action=search&media_type=person&widget=1&query=` |

- Keep `query=` last.
- Movie and show searches go through Floppy's search API. Collection and people searches use TMDb directly and need the TMDb API key.
- Results you already track in Floppy, anime included, carry the same data as widget items: watched state, status, next episode and the matching context menu (for example "Remove from Floppy" instead of "Add to watchlist").
