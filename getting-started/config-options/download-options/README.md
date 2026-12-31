---
description: Settings that control how and which media is downloaded
---

# Download Options

`downloadbars` and `temp_dir` are in [Advanced config options](../options/advanced-config-options.md).

## Download Toggles

### auto\_resume

> ℹ️ Replaces `partfileclean`.

When set to `false`, OF-Scraper deletes `.part` files and can't auto-resume interrupted downloads.

### system\_free\_min

> ℹ️ Set to `0` to disable.

Stops scraping further post areas (`"Space min has been reached"`) once free space drops below the limit. Accepts bytes or a size string such as `10GB`. By default, free space is measured on the disk that holds `save_location` (or each override folder's disk); set `OFSC_DISK_SPACE_CHECK_PATH` only if you want to check a different path.

Checked:

* Before scraping
* Before each download starts

### verify\_all\_integrity

Default `false`. When `true`, ordinary video and audio downloads and Fansly streams are checked with `ffprobe` against the expected duration, and any truncated file is deleted and reported as failed. Requires `ffprobe`. The allowed duration difference can be adjusted with `OFSC_INTEGRITY_TOLERANCE` (default `3` seconds).

### photo\_preview\_fallback

> ℹ️ **Since 3.19.0.**

Default `true`. When OnlyFans sends an empty full-size photo and there is no working duplicate copy in the same post, downloads the smaller preview image instead (saved with `_preview` in the filename). Set to `false` to leave those photos failed. Can also be set with `OFSC_PHOTO_PREVIEW_FALLBACK`.

### nfo

> ℹ️ **Since 3.19.0.**

Default `false`. When `true`, writes an `.nfo` file (caption, date, creator) next to every downloaded video on every run, for Jellyfin, Kodi, and Emby—the same as passing `--nfo`. See [Jellyfin, Kodi and Emby](../../../using-the-scraper/recipes/jellyfin-kodi-emby.md). Can also be set with `OFSC_NFO`.

***

## Media Filtering Options

These settings control which media is downloaded. All of them appear on the **Downloads** tab in **6. Settings & Auth**.

> ℹ️ **Where these live in `config.json` (and `--set`):** `filter` and `max_post_count` are under `download_options`. Size limits, length limits, and the `block_*` ad filters below are under `content_filter_options` (for example, `--set content_filter_options.block_ads=true`).

### filter

Controls which media types to download. Valid values: `Images`, `Audios`, `Videos` (case-insensitive).

### file\_size\_max

Sets the maximum file size allowed for downloads. (Older configs called this `file_size_limit`; it is still read.)

* Ignored if `0` or `None`.
* Value can be in bytes or a human-readable string like `"10MB"`.

### file\_size\_min

Sets the minimum file size allowed for downloads.

* Ignored if `0` or `None`.
* Value can be in bytes or a human-readable string like `"10MB"`.

See [How the size limits work](../../../using-the-scraper/batch-scraping-and-bot-actions/basic-actions/selecting-posts/README.md#how-the-size-limits-work) for what happens to a file outside the limits.

### length\_max

Filters out videos longer than the given length (in seconds).

* Ignored if `0`.
* Applies only to videos.

### length\_min

Filters out videos shorter than the given length (in seconds).

* Ignored if `0`.
* Applies only to videos.

### block\_ads

Default `false`. Skips promotional posts and messages, including cross-promo messages (even without naming another creator), posts from ad-network accounts, disappearing promo posts, and text matching the built-in ad regex. The run summary reports how many ads were skipped. You can override this off for a single run with `--no-block-ads`.

### block\_sticker\_ads

> ℹ️ **Since 3.20.0.**

Default `false`. Opt-in visual and OCR filter that skips free promotional ad images (visual sticker detection works out of the box, and Tesseract OCR also reads text such as tip menus; turning this on in **Settings & Auth** offers to install Tesseract if missing). Paid images are never checked. To scan an existing download library (dry-run preview by default), run `ofscraper db scan-ads`.

### block\_blurred\_previews

> ℹ️ **Since 3.20.0.**

Default `false`. Opt-in filter that skips heavily blurred free preview images. Paid images are never checked.

### max\_post\_count

The maximum number of media items (not posts) to process per creator. `0` means no cap.
