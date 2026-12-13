---
description: Ready-to-use scripts that change how OF-Scraper behaves
---

# Scripts

Every script here is a complete file: copy it as it is, save it, and point OF-Scraper to it.

## Using a script

1. Copy the script into a text editor and save it with a name ending in `.py`, for example `C:\ofscraper\look_alikes.py` or `~/ofscraper/look_alikes.py`. The `.py` ending tells OF-Scraper to run it with Python.
2. Point the script's setting to the file's full path. Each section below names its setting, in the `script_options` section of `config.json`. For a naming script:

   ```json
   "script_options": {
       "naming_script": "C:\\ofscraper\\look_alikes.py"
   }
   ```

   In `config.json`, write each `\` in a Windows path twice, as above. You can also set it in the config menu, or for one run with its command-line option (`--naming-script`, `--after-action-script`).
3. Run OF-Scraper as usual. A script that fails is logged, and the run carries on (a file whose naming script fails keeps its normal name).

What each script is sent and expected to print is in [Script Options](../../getting-started/config-options/script-options.md).

## Naming Scripts

A naming script prints the full path a file is saved at.

### Rename jpeg to jpg

```python
# Saves .jpeg files as .jpg
import json
import pathlib
import sys

data = json.load(sys.stdin)
file = data["file"].replace(".jpeg", ".jpg")
print(pathlib.Path(data["dir"], file))
```

### Keep `:` `?` and other characters as look-alikes

Windows file names can't hold `< > : " / \ | ? *`, so OF-Scraper removes them: a caption like `Q&A: what?` becomes `Q&A what`. This script names each file from its caption, with a look-alike in place of each of those characters, so it becomes `Q&A： what？ 3000.jpg` (the caption, then the media ID).

The name the script is sent has those characters removed already, so it builds the name from the post's caption again. A post without a caption keeps its normal name.

```python
# Names files from the post's caption, with a look-alike in place of each
# character a Windows file name can't hold, e.g. "Q&A: what?" -> "Q&A： what？ 3000.jpg"
import html
import json
import pathlib
import re
import sys

LOOK_ALIKES = str.maketrans({
    "<": "＜", ">": "＞", ":": "：", '"': "＂", "/": "⧸",
    "\\": "⧹", "|": "｜", "?": "？", "*": "＊",
})
MAX_TEXT = 100  # letters of caption to keep

data = json.load(sys.stdin)
name = pathlib.Path(data["file"])
text = (data["post"] or {}).get("text") or ""
text = html.unescape(re.sub(r"<[^>]*>", " ", text))  # OnlyFans captions are HTML
text = re.sub(r"[\x00-\x1f\x7f]", " ", text).translate(LOOK_ALIKES)
text = " ".join(text.split())[:MAX_TEXT].strip(" .")
if text:
    name = f"{text} {data['media_id'] or data['post_id']}{name.suffix}"
print(pathlib.Path(data["dir"], name))
```

To change the name's layout, edit the `name = ...` line. To keep more or less of the caption, change `MAX_TEXT`.

## After Action Scripts

An after-action script runs once for each creator, after their downloads finish. Set it with `after_action_script`.

### Write .nfo files for Jellyfin, Kodi and Emby

Media server apps read an `.nfo` file saved next to a video, with the same name, for the video's title, description and date. This script writes one for each downloaded video, from its post: the caption becomes the description (and the start of it the title), with the post's date and the creator's name.

It runs for the videos each run downloads, not ones downloaded before you set it up. It never replaces an `.nfo` that's already there, so edits made in your media app are kept. Photos are skipped, since these apps don't read `.nfo` files for them. When a video's post has no caption, or with `--text` its post isn't among the posts whose text is saved, the title is the file name.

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

To use a longer or shorter title, change `MAX_TITLE`. In Jellyfin, check that **Nfo** is turned on as a metadata reader in the library's settings.
