# Investigation: Video Sorting in SmartTube Subscriptions Feed

## Summary

The "video sorting" behavior in SmartTube's Subscriptions tab is governed by a single filtering function in `MediaServiceCore` that determines which rows from YouTube's API response to include. This function has been toggled back and forth between two strategies as YouTube changes their subscription feed layout.

## Root Cause: YouTube API Layout Changes

YouTube's subscription feed (`FEsubscriptions`) returns a nested structure:

```
BrowseResult → TabRenderer → SectionListRenderer → ShelfListWrapper
  └── contents: List<Shelf>
      ├── Shelf(shelfRenderer with title="Most relevant")     ← unwanted
      ├── Shelf(shelfRenderer with title="Shorts")            ← unwanted
      ├── Shelf(shelfRenderer with title=null, 3 items)       ← wanted (subscription videos)
      ├── Shelf(gridRenderer with many items)                 ← unwanted (recommendations)
      └── ...
```

The key challenge is filtering **actual subscription videos** from unwanted sections like "Most relevant", "Shorts", and recommendation grids.

## The Two Filtering Strategies

Both strategies live in `ShelfListWrapper.getItems()` in:
**`MediaServiceCore/youtubeapi/src/main/java/com/liskovsoft/youtubeapi/browse/v2/gen/BrowseHelper.kt`** (line 105-112)

### Strategy A: Filter by Title (keep untitled rows)

```kotlin
getContents()?.flatMap { it?.takeIf { it.getTitle() == null }?.getItems() ?: emptyList() }
```

- **Logic**: Subscription video rows have no title; "Most relevant" and "Shorts" rows have titles
- **Assumption**: YouTube labels unwanted sections with titles
- **Breaks when**: YouTube changes to a layout where subscription rows also get titles, or removes titles from recommendation rows

### Strategy B: Filter by Row Size (keep rows with exactly 3 items)

```kotlin
getContents()?.flatMap { it?.getItems()?.takeIf { it.size == SHELVE_ROW_SIZE } ?: emptyList() }
```

- **Logic**: Subscription videos are displayed in shelves of exactly 3 items; recommendations use grids with many more items
- **Assumption**: YouTube's shelf layout uses a consistent row size of 3
- **Breaks when**: YouTube changes the shelf row size, or recommendation sections also use rows of 3

## Commit History (Chronological)

| Date | Commit | Strategy | Reason |
|------|--------|----------|--------|
| Oct 31, 2025 | `72e74e61` "subscriptions ordering fix" | **A** (title filter) | Initial fix: filter untitled rows to exclude "Most relevant" and "Shorts" |
| Jan 12, 2026 | `284b6981` "Subscriptions: sorting fix?" | **B** (row size) | Title-based filtering broke; switched to row-size approach |
| Jan 16, 2026 | `73ac3820` "Subscriptions: another sorting fix" | **A** (title filter) | Row-size approach broke; reverted to title filter |
| Feb 20, 2026 | `635d8824` "subscriptions order fix" | **B** (row size) | YouTube changed to "combined approach" with no titles; grid for recommendations + shelf for content |

## Current State (as of commit `635d8824`)

The current implementation uses **Strategy B** (row size = 3):

```kotlin
internal fun ShelfListWrapper.getItems(): List<ItemWrapper?>? =
    // Remain only untitled rows. Helps to filter Subscriptions from "Most relevant" and "Shorts".
    //getContents()?.flatMap { it?.takeIf { it.getTitle() == null }?.getItems() ?: emptyList() }
    // The new approach: filter Subscriptions from 'Most relevant' by keeping the same size rows
    // NOTE: new subscriptions use combined approach. No titles.
    // grid for the long line of the recommendations, shelf for the content
    // e.g. "contents" : [ { "gridRenderer": {...} }, { "shelfRenderer": {...}, { "shelfRenderer": {...} }
    getContents()?.flatMap { it?.getItems()?.takeIf { it.size == SHELVE_ROW_SIZE } ?: emptyList() }
```

YouTube now uses a combined layout:
- `gridRenderer` — contains a long row of recommendations (filtered OUT because size != 3)
- `shelfRenderer` — contains subscription content in rows of 3 (kept because size == 3)

## Data Model

Key classes (defined in `BrowseItems.kt`):

```kotlin
// The subscription feed section
data class ShelfListWrapper(
    val contents: List<Shelf?>?,
    val continuations: List<ContinuationItem?>?
)

// A single row/section within the feed
data class Shelf(
    val shelfRenderer: ShelfRenderer?,      // Titled/untitled shelf with items
    val gridRenderer: GridRenderer?,         // Grid layout (recommendations)
    val playlistVideoListRenderer: ...,
    val videoRenderer: VideoItem?
)
```

## Potential Improvements

1. **Combine both strategies**: Use title filtering AND row-size filtering together as a more robust heuristic:
   ```kotlin
   getContents()?.flatMap {
       it?.getItems()?.takeIf {
           items -> items.size == SHELVE_ROW_SIZE || it?.getTitle() == null
       } ?: emptyList()
   }
   ```

2. **Use renderer type**: Instead of heuristics, check if the shelf uses `shelfRenderer` (subscription content) vs `gridRenderer` (recommendations):
   ```kotlin
   getContents()?.flatMap {
       it?.takeIf { it.shelfRenderer != null && it.gridRenderer == null }?.getItems() ?: emptyList()
   }
   ```

3. **Exclude known unwanted sections by title**: Rather than keeping untitled rows, exclude specific known titles like "Most relevant" and "Shorts".

## Build & Distribution Context

- This code is in the `MediaServiceCore` submodule (currently at commit `1b459f54`)
- Shipped in SmartTube version **30.87** (versionCode 2279)
- Beta builds: `stbeta` flavor → `org.smarttube.beta`
- Updates distributed via GitHub Releases JSON manifest
- CI/CD: GitHub Actions builds on push to `master`
