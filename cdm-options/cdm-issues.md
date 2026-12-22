# Manual CDM issues

Problems you may see when getting or using your own CDM files (`--key-mode manual`).

## Problems getting the key files

These errors come from the tool that gets your key files, not from OF-Scraper.

| Message | What it means | What to do |
| --- | --- | --- |
| `Insufficient functions hooked`, and `SDK API: 37` higher up | The emulator runs Android 17, which KeyDive doesn't support yet. | Make a new emulator with Android 12 or 13, as in [Before you start](README.md#before-you-start). |
| `404 Client Error: Not Found` for `kaltura-device-info-release.apk` | The test app that `-a player` uses was removed from GitHub. | Run `keydive -kw -a web` instead. |
| `keydive ... requires protobuf<6.0.0,>=5.29.5, but you have protobuf 3.19.0` | Another key tool replaced the `protobuf` version KeyDive needs. | Use only KeyDive, in [its own environment](README.md#before-you-start). |
| `Descriptors cannot be created directly` when you run `dump_keys.py` | That older tool doesn't work with the `protobuf` version KeyDive needs. | Use KeyDive instead. You don't need both. |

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
