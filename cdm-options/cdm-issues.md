# Manual CDM issues

Problems you may see when getting or using your own CDM files (`--key-mode manual`).

## Problems getting the key files

These errors happen in KeyDive or other key-extraction tools while you are creating your key files — not inside OF-Scraper itself.

| Error message | What it means | How to fix it |
| --- | --- | --- |
| `Insufficient functions hooked`, and `SDK API: 37` higher up | Your virtual phone is running Android 17, which KeyDive doesn't support yet. | Create a new virtual phone in Device Manager using Android 12 or 13 — see [Create the virtual phone with Android 12 or 13](README.md#create-the-virtual-phone-with-android-12-or-13). |
| `404 Client Error: Not Found` for `kaltura-device-info-release.apk` | The `-a player` option tries to download a test app that is no longer on GitHub. | Run `keydive -kw -a web` instead. |
| `keydive ... requires protobuf<6.0.0,>=5.29.5, but you have protobuf 3.19.0` | Another key tool installed a different version of `protobuf` than KeyDive needs. | Use only KeyDive, installed in [its own Python folder](README.md#before-you-start). |
| `Descriptors cannot be created directly` when you run `dump_keys.py` | `dump_keys.py` is an older tool that clashes with the packages KeyDive uses. | Skip `dump_keys.py` and use KeyDive on its own — you only need one tool. |

***

## Only protected videos fail

Photos and regular videos download fine, but protected (DRM) videos fail.

1. **Check your key files:** Run `ofscraper doctor` and check the `key files` line. This confirms OF-Scraper can find and read both files (`private_key.pem` and `client_id.bin`), though it can't tell whether OnlyFans still accepts them.
2. **Try playing the video in your browser:** Sign in to OnlyFans with the same account and play the video there. If it won't play in your browser either, the problem isn't your key files.
3. **Check your connection or VPN:** If the log mentions `403` or `link was rejected`, follow [Still getting 403s](../faq/login-and-auth.md#still-getting-403s) first. VPNs are a common cause.
4. **Make a fresh pair of key files:** If the video plays in your browser and everything else downloads normally, OnlyFans may have stopped accepting your current key files — even ones that worked for a long time can stop working. Follow [CDM Setup](README.md#manual) to create a new pair of key files, then test with one protected video.

***

## "Descriptors cannot not be created directly" (protobuf error)

DRM videos fail in OF-Scraper, and its log shows:

```
TypeError: Descriptors cannot not be created directly.
If this call came from a _pb2.py file, your generated code is out of date and
must be regenerated with protoc >= 3.19.0.
If you cannot immediately regenerate your protos, some other possible workarounds are:

 1. Downgrade the protobuf package to 3.20.x or lower.
 2. Set PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python (but this will use pure-Python parsing and will be much slower).
```

**What it means:** the manual CDM uses `pywidevine`, which relies on the `protobuf` package. The error appears when an old `pywidevine` is installed next to a newer `protobuf` that it wasn't built for.

**How to fix it:**

1. Reinstall OF-Scraper the way the [install guide](../installation/README.md) describes. The fork pins versions that work together (`pywidevine` 1.9 with a current `protobuf`), so a clean install doesn't hit this error. The Docker images and release binaries already include them.
2. If you can't reinstall yet, set the environment variable `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION=python` before running OF-Scraper. It works around the error, but decoding is slower.

Background: [VideoHelp forum thread](https://forum.videohelp.com/threads/408031-Dumping-Your-own-L3-CDM-with-Android-Studio/page9#post2697726).
