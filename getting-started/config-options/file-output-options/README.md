---
description: Settings for File Names
---

# File Output Options

## Save Path Options

[Placeholders](customizing-save-path.md)

### save\_location

Root save folder.

### dir\_format

Format for directory paths.

### file\_format

Format for file names.

### textlength

Sets a cap on the `{text}` placeholder; `0` means no limit.

Whether the cap counts words or letters is set by `text_type_default`. The `--textlength` and `--text-type` arguments override both settings for one run.

### space\_replacer

> ℹ️ **Filename only:** This setting applies only to the filename and doesn't affect parent directories.

Replaces all spaces in the filename with this character. Use it together with the `{text}` placeholder.

### text\_type\_default

Whether `textlength` counts words or letters: `word` or `letter` (default `letter`).

* Applies unless `--text-type` is passed.
* In `word` mode, words are split on `space_replacer` (or a space), so the cap still works when `space_replacer` isn't a space.

### truncation\_default

* When `true`, text calculated to exceed the system path limit is shortened.
* Files whose paths still exceed the limit may fail.

### filename\_collision

> ℹ️ **Since 3.15.0.** This setting isn't in 3.14.7 and earlier. See [Fork Changes](../../../fork-changes.md).

Controls what happens when a download's path is already taken by a different file (for example, when `file_format` uses `{text}` and two posts have the same text):

* `media_id` (default): keep both. The new download is saved as `name_<media_id>` (then `name_<media_id>_2` and so on), and the database records the name it was actually saved under. If the existing file has identical content, it's reused instead of saving a copy.
* `overwrite`: the old behaviour. The larger of the two files is kept and the other is lost.
* Can also be set with the `OFSC_FILENAME_COLLISION_DEFAULT` environment variable.

To re-download media lost to collisions in older versions, see [Recover Filename Collisions](../../../using-the-scraper/recipes/recover-filename-collisions.md).

### forbidden\_characters

> ℹ️ **Since 3.19.0.** On 3.18.2 or older, use the [look-alikes naming script](../../../using-the-scraper/recipes/scripts.md#keep-and-other-characters-as-look-alikes).

Characters like `< > : " / \ | ? *` aren't allowed in Windows file names. Choose what OF-Scraper does when they show up in a caption or label:

* `remove` (default): drops them (`Q&A: what?` → `Q&A what`).
* `replace`: swaps them for look-alike symbols (`Q&A: what?` → `Q&A： what？`).

You can change this in the config menu, or in `config.json`:

```json
"file_options": {
    "forbidden_characters": "replace"
}
```

Can also be set with the `OFSC_FORBIDDEN_CHARACTERS_DEFAULT` environment variable. On macOS and Linux, non-caption parts of a filename only replace `/`; custom `naming_script` output is left as-is.

### date

The date syntax doesn't use bracket notation; it follows Arrow's format tokens. See [Arrow supported tokens](https://arrow.readthedocs.io/en/latest/guide.html#supported-tokens).

If you need additional help, open an issue in the repository.

***

## Livestream, per-type, and per-creator overrides (`creator_options`, `type_options`, `live_options`)

You can override `save_location`, `dir_format`, or `file_format` for individual creators, specific content areas/media types, or livestream recordings without changing your default `file_options`. You can edit these visually in **6. Settings & Auth** → **Paths & Per-Creator** (with a live path preview), or in `config.json`.

### Precedence order

When OF-Scraper resolves a file's path, it checks these sections in order and uses the first non-empty value for each field:

1. `creator_options.<username_or_id>` *(since 3.20.0 — matched by username or numeric account ID, case-insensitive; for livestream recordings, only `save_location` applies here so post placeholders don't affect stream names)*
2. `type_options.<type>` (for a download: its area name, its `responsetype` key, then its media type; for a livestream: `livestreams` or `live`)
3. `live_options` (livestream recordings only)
4. `file_options` (or the built-in livestream defaults below)

### Built-in livestream defaults

When `live_options` (and `type_options.livestreams`) leave a field empty, livestream recordings use:

* `dir_format`: `{sitename}/{model_username}/Livestreams`
* `file_format`: `{model_username}_{date}_live`

### Partial override inheritance

Each entry in `creator_options`, `type_options`, or `live_options` only needs to set the fields you want to change (`save_location`, `dir_format`, or `file_format`). Any omitted or empty field inherits from the next level down.

Supported `type_options` keys include area/response types (`livestreams`, `live`, `messages`, `stories`, `highlights`, `timeline`, `posts`, `pinned`, `archived`, `streams`, `profile`) and media types (`videos`, `images`, `audios`, `text`).

```json
"creator_options": {
    "creator_one": {
        "save_location": "/mnt/favorites"
    }
},
"live_options": {
    "save_location": "/mnt/streams",
    "dir_format": "{sitename}/{model_username}/Livestreams",
    "file_format": "{model_username}_{date}_live"
},
"type_options": {
    "livestreams": {
        "save_location": "/mnt/fast_nvme/live"
    },
    "messages": {
        "dir_format": "{model_username}/DMs/{mediatype}/"
    },
    "videos": {
        "save_location": "/mnt/bulk_media/videos"
    }
}
```

See [Example Configs](../example-configs.md#livestream-and-per-type-path-overrides) and [config.json keys](../../../reference/config.md) for the complete key reference.

***

## Other Related Options

These options also affect the final file name.

### responsetype

[Responsetype Placeholders](remapping-responsetype.md)

***

## metadata

[Setting metadata path](../setting-metadata-path.md)

Metadata is mainly used for:

* Duplicate checking
* Speeding up profile scans

It can also be shared with other programs via the `.db` files created.
