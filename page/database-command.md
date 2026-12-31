---
description: Print or export what the database holds, without contacting the site
---

# Database Command

`ofscraper db` reads the media rows in each selected creator's `user_data.db` and prints them as a table. It makes no API calls for the media itself.

```sh
ofscraper db --usernames creatorname
```

## Choosing rows

It takes the usual options:

* **Creators:** `-u` and the other user selection options.
* **Areas:** `-o`, for example `-o messages,purchased`.
* **Media filters:** type, size, length, downloaded, locked, preview, protected and dates.
* **`--post-id` and `--media-id`:** one id, or several separated by commas or spaces.
* **Order and limit:** `--db-sort`, `--db-asc` and a hard limit.

See [Command-line options](../reference/cli.md#db) for the full list.

## Exporting

`-ep PATH` or `--export PATH` also writes the rows to a `.csv`. With several creators, every creator's rows go into the one file.

## What it changes

Nothing, unless you pass `--unmark-permanent-skips`.

* Databases are opened read-only, so it works on read-only files and network shares (`\\server\share`).
* A creator with no database is skipped with a short message. No empty file or folder is created.
* A database it can't read is named and skipped, and the other creators still show.
* Databases from older versions, missing newer columns, work.
* Over all areas, a database that holds several creators shows only the chosen creator's media.

### Undoing permanent skips

`--unmark-permanent-skips` keeps only the rows that the [skip download script](../getting-started/config-options/script-options.md#skip-download-script-skip_download_script) skipped for good, prints them, and sets them back to not downloaded. The next normal run asks the script about them again. Narrow it with the creator options, `--post-id` or `--media-id`.

* Real downloads are never touched.
* A media's download state is kept on all of its rows, so its rows in other posts change too.

## Scanning existing libraries for ads (3.20.0+)

`ofscraper db scan-ads` scans your already-downloaded library for promotional ad images and blurred previews using the same visual/OCR detection as `block_sticker_ads` and `block_blurred_previews`. By default it only previews what it found and changes nothing:

```sh
# Preview flagged images in your configured save_location (dry run)
ofscraper db scan-ads

# Move flagged images into _quarantined_ads/ and mark them skipped in user_data.db
ofscraper db scan-ads --apply
```

You can also run it from **5. Tools & Doctor** → **Maintenance Tools** inside the interactive app.

## Importing OF-DL history (3.20.0+)

If you are migrating from OF-DL, `ofscraper db import-ofdl` (or `ofscraper import_ofdl`) copies OF-DL's download history into OF-Scraper's SQLite databases offline so files you already have aren't downloaded again:

```sh
# Preview what would be imported (dry run)
ofscraper db import-ofdl "/path/to/OF-DL"

# Apply the import
ofscraper db import-ofdl "/path/to/OF-DL" --apply
```

You can also run this from **5. Tools & Doctor** → **Maintenance Tools** in the app. See [IMPORTING_OFDL.md](https://github.com/cloakedkeys/OF-Scraper-Community/blob/main/IMPORTING_OFDL.md) for `--path-map`, `--id`, and moving files into OF-Scraper's naming format afterwards.

> ℹ️ **Fork:** the read-only behaviour, the working `--post-id` and `--media-id`, and `--unmark-permanent-skips` came in 3.16.6; `scan-ads` and `import_ofdl` came in 3.20.0. See [Fork Changes](../fork-changes.md).
