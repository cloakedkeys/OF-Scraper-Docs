---
description: Ready-to-use scripts that change how OF-Scraper behaves
---

# Scripts

Every script here is a complete file: copy it as it is, save it, and point OF-Scraper to it.

## Using a script

1. Copy the script into a text editor and save it with a name ending in `.py`, for example `C:\ofscraper\look_alikes.py` or `/home/you/ofscraper/look_alikes.py`. The `.py` ending tells OF-Scraper to run it with Python.
2. Point the script's setting to the file's full path (OF-Scraper doesn't expand `~`). Each section below names its setting, in the `script_options` section of `config.json`. For a naming script:

   ```json
   "script_options": {
       "naming_script": "C:\\ofscraper\\look_alikes.py"
   }
   ```

   *(On macOS/Linux, use a full path like `"/home/you/ofscraper/look_alikes.py"`. In `config.json`, write each `\` in a Windows path twice, as above.)* You can also set it in the config menu, or for one run with its command-line option (`--naming-script`, `--after-action-script`).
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

> ℹ️ **On 3.19.0 and newer, you don't need this script.** Set [`forbidden_characters`](../../getting-started/config-options/file-output-options/README.md#forbidden_characters) to `replace` in `config.json` (or in the config menu) instead. Only use this script on 3.18.2 or older.

Windows doesn't allow `< > : " / \ | ? *` in file names, so OF-Scraper normally drops them (`Q&A: what?` → `Q&A what`). This script names each file from its caption and media ID using look-alike symbols instead (for example, `Q&A： what？ 3000.jpg`). Posts without a caption keep their normal name.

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

Use the `--nfo` option (or set `download_options.nfo` to `true` in `config.json`). For 3.18.2 or older, an after-action script that does the same is on the [Jellyfin, Kodi and Emby](jellyfin-kodi-emby.md#older-versions) page.
