# CDM Setup

To handle encrypted content, you need a CDM (Content Decryption Module). You'll know it's needed if you see `tempvideo` and `tempaudio` files. Decrypting also requires `ffmpeg` 6 or newer.

### Manual

This method is recommended for its reliability and independence from third-party service outages or shutdowns.

#### Before you start

You don't need a real Android phone. You can use the free virtual Android phone (emulator) built into [Android Studio](https://developer.android.com/studio) on Windows, macOS, or Linux. Pick these options when setting it up to avoid the most common problems:

| Setting | What to pick | Why |
| --- | --- | --- |
| Android version | **Android 12 or 13** (API 31 or 33) | Android Studio often suggests the newest version first, but KeyDive doesn't support Android 17 (API 37) yet. |
| System image | **Google APIs** (not **Google Play**) | KeyDive needs extra system access (root) to read the keys, which Google Play images block. |
| Processor type | `arm64-v8a` on Apple Silicon Macs (M1, M2, M3, M4…), or `x86_64` on Intel Macs and most PCs | Picking the wrong type makes the virtual phone very slow or fail to start. Download the matching `frida-server` file for the same type. |
| Key tool | **Only KeyDive**, in its own Python folder (virtual environment) | Older tools like `dumper` (`dump_keys.py`) install conflicting helper packages (`protobuf`) that break KeyDive. |

To install KeyDive cleanly in its own folder so it doesn't clash with anything else on your computer, run these three commands one at a time.

**macOS or Linux (Terminal):**

```sh
python3 -m venv keydive-env
source keydive-env/bin/activate
pip install keydive
```

**Windows (Command Prompt — search for `cmd` in the Start menu; PowerShell blocks the activation step by default):**

```bat
py -m venv keydive-env
keydive-env\Scripts\activate.bat
pip install keydive
```

If you close your terminal and open a new one later, run the second line (`source keydive-env/bin/activate` on macOS/Linux, or `keydive-env\Scripts\activate.bat` on Windows) again before running `keydive`.

#### Setup

1. Follow the [KeyDive README](https://github.com/hyugogirubato/KeyDive/blob/main/README.md) to extract your two CDM files:
   * Private key file (`private_key.pem`)
   * Client ID file (`client_id.bin`)
2. Save both files to an easily accessible location.

> ⚠️ **Use `-a web`, not `-a player`.** KeyDive's README runs `keydive -kw -a player`, which installs the Kaltura DRM test app from GitHub. That repository has been removed, so the install fails with `404 Client Error: Not Found`. Run `keydive -kw -a web` instead: it uses web playback and doesn't need the Kaltura app. Guides that copy the old command (such as the wvg wiki's AVD guide) fail the same way.

If KeyDive stops with an error, see [Problems getting the key files](cdm-issues.md#problems-getting-the-key-files).

Once the paths are set (below), run `ofscraper doctor` to check that both files are found.

> ℹ️ **The default key mode is `manual`.** You only need to set the two file paths below.

#### Changing via config manually

In the `cdm_options` section of `config.json`, if your config still says `cdrm`, change `key-mode-default` to `manual`:

```text
"key-mode-default": "manual"
```

Set `private-key` and `client-id` to the full paths of your CDM files (quotes from Windows' "Copy as path" are accepted):

```text
"private-key": ".../private_key.pem"
"client-id": ".../client_id.bin"
```

You can also pass `--key-mode manual`, `--private-key`, and `--client-id` for a single run.

#### Changing via the prompt menu

1. From the main menu, go to **Edit config.json file** → **CDM Options**.

<details>

<summary>prompt menu</summary>

[Using Prompts](../using-the-scraper/using-prompts/README.md)

</details>

2. When prompted, choose `manual` for the key mode, then enter the full path for `client-id` and `private-key` (in that order).

### CDRM

> ⚠️ **Deprecated:** `cdrm` is deprecated and will be removed. The default address (`cdrm-project.com`) is never contacted, so protected videos fail in `cdrm` mode with a message to use `manual`. It works only with a server you run yourself (set in `OFSC_CDRM_URL`), and that server receives your request headers and cookies.

#### Changing via config manually

Set `key-mode-default` in `config.json`:

```text
"key-mode-default": "cdrm"
```

Or pass `--key-mode` on the command line:

```sh
--key-mode cdrm
```

#### Changing via the prompt menu

1. From the main menu, go to **Edit config.json file** → **CDM Options**.
2. Choose `cdrm` when prompted for the key mode.
