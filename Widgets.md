Any Floppy list can be a skin widget. In your skin, customise the home menu → choose a widget → Add-ons/Video add-ons → Floppy → browse to the list and pick it. Or paste a path from below. Tools → **Show widget paths** lists them all inside Kodi.

- Widgets never show a "Next page" item.
- Add `&limit=30` to a path to change how many items a widget shows.

## Keeping widgets up to date

Add this to the end of a widget's path so it reloads when Floppy has something new to show:

```
&reload=$INFO[Window(Home).Property(floppy.widget_reload)]
```

Widgets show cached lists straight away, and Floppy's background service refreshes them and reloads the widgets when what they show has changed. Settings → Advanced → **Refresh widgets automatically** decides when that happens:

- **Off** (default): lists stay cached until you change something from Kodi (watching, marking watched, watchlist changes), and then only those refresh.
- **On**: lists are also fetched again after "Keep lists for" and "Keep Discover rows for", to pick up changes made outside Kodi.

## All Videos

Films, series and anime together, last watched first.

| List | Path |
|---|---|
| In Progress | `plugin://plugin.video.floppy/?action=list&cat=all_in_progress` |
| Next Up | `plugin://plugin.video.floppy/?action=list&cat=all_next_up` |
| Continue Watching | `plugin://plugin.video.floppy/?action=list&cat=continue_watching` |

## Movies

| List | Path |
|---|---|
| Continue Watching | `plugin://plugin.video.floppy/?action=list&cat=movies_continue` |
| Top Picks For You | `plugin://plugin.video.floppy/?action=list&cat=movies_top_picks` |
| Trending | `plugin://plugin.video.floppy/?action=list&cat=movies_trending` |
| All-Time Greats You Haven't Seen | `plugin://plugin.video.floppy/?action=list&cat=movies_greats` |
| Coming Soon | `plugin://plugin.video.floppy/?action=list&cat=movies_coming_soon` |
| Comfort Rewatches | `plugin://plugin.video.floppy/?action=list&cat=movies_comfort` |
| Watchlist | `plugin://plugin.video.floppy/?action=list&cat=movies_watchlist` |
| New On Your Watchlist | `plugin://plugin.video.floppy/?action=list&cat=movies_watchlist_new` |
| Watchlist: Not Out Yet | `plugin://plugin.video.floppy/?action=list&cat=movies_watchlist_unreleased` |
| Upcoming Releases | `plugin://plugin.video.floppy/?action=list&cat=movies_upcoming` |
| Recently Watched | `plugin://plugin.video.floppy/?action=list&cat=movies_history` |
| Watched | `plugin://plugin.video.floppy/?action=list&cat=movies_completed` |
| Rated By You | `plugin://plugin.video.floppy/?action=list&cat=movies_rated` |
| Recently Added | `plugin://plugin.video.floppy/?action=list&cat=movies_recently_added` |
| My Collection | `plugin://plugin.video.floppy/?action=list&cat=movies_collection` |
| Paused | `plugin://plugin.video.floppy/?action=list&cat=movies_paused` |
| Dropped | `plugin://plugin.video.floppy/?action=list&cat=movies_dropped` |

## TV

| List | Path |
|---|---|
| Next Up | `plugin://plugin.video.floppy/?action=list&cat=tv_next_up` |
| Continue Watching | `plugin://plugin.video.floppy/?action=list&cat=tv_continue` |
| Top Picks For You | `plugin://plugin.video.floppy/?action=list&cat=tv_top_picks` |
| Clear Out Next | `plugin://plugin.video.floppy/?action=list&cat=tv_clear_out` |
| Trending | `plugin://plugin.video.floppy/?action=list&cat=tv_trending` |
| All-Time Greats You Haven't Seen | `plugin://plugin.video.floppy/?action=list&cat=tv_greats` |
| Coming Soon | `plugin://plugin.video.floppy/?action=list&cat=tv_coming_soon` |
| Comfort Rewatches | `plugin://plugin.video.floppy/?action=list&cat=tv_comfort` |
| Upcoming Episodes | `plugin://plugin.video.floppy/?action=list&cat=tv_upcoming` |
| Recently Aired | `plugin://plugin.video.floppy/?action=list&cat=tv_recently_aired` |
| Watching | `plugin://plugin.video.floppy/?action=list&cat=tv_watching` |
| In Progress: Not Caught Up | `plugin://plugin.video.floppy/?action=list&cat=tv_in_progress` |
| Watchlist | `plugin://plugin.video.floppy/?action=list&cat=tv_watchlist` |
| Recently Watched | `plugin://plugin.video.floppy/?action=list&cat=tv_history` |
| Watched | `plugin://plugin.video.floppy/?action=list&cat=tv_completed` |
| Rated By You | `plugin://plugin.video.floppy/?action=list&cat=tv_rated` |
| Recently Added | `plugin://plugin.video.floppy/?action=list&cat=tv_recently_added` |
| My Collection | `plugin://plugin.video.floppy/?action=list&cat=tv_collection` |
| Paused | `plugin://plugin.video.floppy/?action=list&cat=tv_paused` |
| Dropped | `plugin://plugin.video.floppy/?action=list&cat=tv_dropped` |

## Discover rows

```
plugin://plugin.video.floppy/?action=discover_row&media_type=movie&key=top_picks_for_you
```

`media_type` is `movie`, `tv` or `anime`. The available keys are:
- `top_picks_for_you`
- `trending_right_now`
- `all_time_greats_unseen`
- `coming_soon`
- `comfort_rewatches`
- `clear_out_next` (TV and anime only)

Rows from Discover's "More rows" need `&show_more=1` added to the path.

## Your lists and home rows

Your Floppy lists and Floppy home rows are under **My Lists** and **Floppy Home Rows**. Browse to one to use it as a widget.

## What the lists use

- **Continue Watching**: Floppy's saved resume positions, written by this add-on's service and by Plex/Jellyfin/Emby webhooks if you use them.
- **Next Up / In Progress**: in-progress shows that aren't caught up, with Floppy's next released, unwatched episode. The All Videos versions rank films, series and anime together by your most recent activity (finished plays and saved positions).
- **Discover rows**: Floppy's Discover. They're empty if Discover is turned off in Floppy, and the Trakt-sourced rows need Floppy to reach Trakt.
- **Upcoming / Recently Aired**: Floppy's calendar for things you track.
- **Everything else**: your Floppy library with status and sort filters.
