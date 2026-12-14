---
description: Browse posts in PostTable, pick visible columns with the Columns (v) tab, and filter or sort Check Mode tables
---

# PostTable & Column Selector

Check Mode gives you five tabs so you can browse either individual files or whole posts, pick which columns you want to see, and manage your download cart:

* **MediaTable:** One row per media item (photo, video, or audio).
* **PostTable:** One row per post, summarizing all media inside it.
* **Cart:** Items you've queued for download.
* **Console:** Live log and download progress.
* **Columns (`v`):** Checkboxes to show or hide columns on MediaTable/Cart and PostTable.

## Browsing by post (PostTable)

**PostTable** groups media by post so you can compare posts before deciding what to download or buy. Each row summarizes:

* **All vs. New counts:** Total media items in the post versus items you haven't downloaded yet (deduplicated).
* **Durations:** Total and new video/audio lengths.
* **Shared Bundles (`Shared_Bundles`):** Shows when a post shares media with other posts.
* **Per-item pricing:** Cost per photo, per video second, and per media item.

### Price labels

| Label | Meaning |
|---|---|
| `Free` | The post was free to begin with |
| `Unlocked` | You already bought/unlocked the post |
| `All Dupes` | You already own every media item in the post |
| `N/A` | The post has no media of that type (e.g. per-photo price on a video-only post) |
| `$X.XX` / `$X.XX/s` | Price for a locked post (total, per item, or per video second) |

### Jumping from a post to its media (`f`)

Highlight any post in **PostTable** and press `f` (**Inspect Post Media**) to filter **MediaTable** to that post's `Post_ID` and switch straight to **MediaTable**.

## Showing and hiding columns (`v` and `h`)

Press `v` (or click the **Columns (`v`)** tab) to open the column selector.

* **MediaTable / Cart** and **PostTable** each have their own column checklist.
* `Number` and `Download_Cart` are pinned and always stay visible.
* **Apply** updates columns for the current session only.
* **Save as Default** saves your column choices to cache so future Check Mode runs start with them.
* **Reset Defaults** clears saved preferences and restores the default columns.

### Quick column toggles

* **`h`** (on MediaTable or Cart): Quickly shows or hides the extra detail columns (`Post_Media_Count`, `Responsetype`, `Price`, `Post_ID`, and `Media_ID`). Your choice is remembered.
* **Toggle Post Audio Columns** (in the Columns tab): Shows or hides post audio metrics and `Post_Date` on PostTable.

## Headers, sorting, filtering, and paging

* **Two-line headers:** Multi-word column headers wrap onto two lines so more columns fit on screen. Click any header to sort by that column (clicking `Download_Cart` selects or clears the current page).
* **Price sorting:** `Free` sorts as `$0.00`. `Unlocked` and `N/A` stay pinned at the bottom whether sorting ascending or descending.
* **Length sorting and filtering:** Durations of a day or longer and fractional seconds sort and filter accurately.
* **Per Page:** Changing the `Per Page` box waits until you pause typing before redrawing. Leaving it blank or entering `0` resets to `100`.
* **Page cart shortcuts:** Page actions (`a`, `u`, `e`, `c`) apply only to the rows currently shown on the page.

### Post Filters (`Ctrl+S` on PostTable)

* **Price:** Enter `0` to show only `Free` posts. Leave min or max blank to leave that side open.
* **Contains Media:** Leave all unchecked to match every post. Checking multiple types requires at least one of **each** checked type.
* **Post Type:** Matches posts belonging to **any** checked response type (timeline, messages, archived, etc.).
* **Dates:** When a date bound is set, posts with no date are hidden.
