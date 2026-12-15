---
description: Show captions, dates and creators in Jellyfin, Kodi and Emby with .nfo files
---

# Jellyfin, Kodi and Emby

Media server apps such as Jellyfin, Kodi and Emby show a folder of downloads as bare file names. They read an `.nfo` file saved next to a video, with the same name (`clip.mp4` and `clip.nfo`), for its title, description and date. OF-Scraper can write one for each video it downloads.

## Writing .nfo files with `--nfo`

> ℹ️ **Since 3.19.0.** On 3.18.2 or older, use the [script below](#older-versions).

Add `--nfo` to a run:

```sh
ofscraper --nfo
```

To turn it on for every run without passing `--nfo`, set `download_options.nfo` to `true` in `config.json` (or enable it in the config menu):

```json
"download_options": {
    "nfo": true
}
```

After each creator's downloads, every downloaded video of theirs that has no `.nfo` gets one. Each file holds:

* the post's caption as the description, and the start of it as the title (the file name when there's no caption)
* the post's date
* the creator's name, as the studio and as a tag

```xml
<?xml version='1.0' encoding='utf-8'?>
<movie>
  <title>Q&amp;A: what?</title>
  <plot>Q&amp;A: what?</plot>
  <premiered>2024-01-03</premiered>
  <studio>a_creator</studio>
  <tag>a_creator</tag>
</movie>
```

* **Videos you already have get one too.** The files are built from the creator's database, so one run with `--nfo` covers your whole library, and nothing is downloaded again.
* **An `.nfo` already there is kept,** so edits made in your media app aren't overwritten.
* Photos are skipped, since these apps don't read `.nfo` files for them. So are videos no longer on disk.
* Nothing is written in a dry run or when you stop a run.

## Setting up your media app

Add your download folder (`save_location`) as a **Movies** library (the `.nfo` files use `<movie>` tags), make sure **Nfo** is enabled as a metadata reader in the library's settings (Jellyfin and Emby), and run a library scan to pick up the new `.nfo` files. Kodi reads `.nfo` files by default.

## Older versions

<details>

<summary>An after-action script that writes .nfo files</summary>

Set this script as `after_action_script` (see [Using a script](scripts.md#using-a-script)). After each creator's downloads, it writes the same `.nfo` files as `--nfo`, with two differences:

* It only covers the videos each run downloads, not ones you already had.
* If `--text` didn't save a video's post text, the script falls back to the file name as the title.

```python
# Writes an .nfo file next to each downloaded video, so Jellyfin, Kodi and
# Emby show the post's caption, date and creator. Set as after_action_script.
import html
import json
import pathlib
import re
import sys
import xml.etree.ElementTree as ET

MAX_TITLE = 80  # letters of caption used as the title

data = json.load(sys.stdin)
creator = data["username"]
post_of = {m["id"]: p for p in data["posts"] for m in (p.get("media") or [])}

for media in data["media"]:
    path = pathlib.Path(media.get("filepath") or "")
    if media.get("type") not in ("video", "gif") or not path.is_file():
        continue
    nfo = path.with_suffix(".nfo")
    if nfo.exists():  # keep one written before, or edited in your media app
        continue
    post = post_of.get(media["id"], {})
    text = re.sub(r"<br\s*/?>", "\n", post.get("text") or "")
    text = html.unescape(re.sub(r"<[^>]*>", "", text)).strip()  # OnlyFans captions are HTML
    date = (post.get("postedAt") or post.get("createdAt") or "")[:10]
    title = " ".join(text.split())[:MAX_TITLE] or path.stem

    movie = ET.Element("movie")
    for tag, value in [("title", title), ("plot", text), ("premiered", date),
                       ("studio", creator), ("tag", creator)]:
        if value:
            ET.SubElement(movie, tag).text = value
    ET.indent(movie)
    ET.ElementTree(movie).write(nfo, encoding="utf-8", xml_declaration=True)
    print(f"wrote {nfo}", file=sys.stderr)
```

To use a longer or shorter title, change `MAX_TITLE`.

</details>
