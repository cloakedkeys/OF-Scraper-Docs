---
description: From nothing installed to your first download, one step at a time
---

# Beginner's Guide

New to Python and the command line? Follow these steps in order. Each one links to the page with the details. Commands go in a terminal: **PowerShell** on Windows, **Terminal** on macOS and Linux. Copy each one, paste it in, and press Enter.

## 1. Install uv

uv installs OF-Scraper and the Python it needs, so you don't install Python yourself. Follow the [uv installation guide](https://docs.astral.sh/uv/getting-started/installation/), then close the terminal and open a new one.

## 2. Install OF-Scraper

```sh
uv tool install "ofscraper-community[ffmpeg]"
```

The `[ffmpeg]` part includes FFmpeg, which is needed for protected videos. If you then get `ofscraper` not found, run `uv tool update-shell`, then open a new terminal. Other ways to install are on the [Install](../installation/README.md) page.

## 3. Run it once

```sh
ofscraper
```

This creates your config folder, `.config/ofscraper` in your home folder ([Config Location](config-options/config-location.md)), and opens the menu. Press `Ctrl+C` to close it—you'll finish setting up your login next.

## 4. Set up your login

Follow [Auth](auth.md). [Logging in with your browser](auth.md#log-in-with-your-browser) is the easiest.

## 5. Set up DRM keys

Protected (DRM) videos need two key files. Follow [CDM Setup](../cdm-options/README.md). You can skip this step for now: everything else downloads without it.

## 6. Check your setup

```sh
ofscraper doctor --online
```

Each line says PASS, WARN, FAIL or SKIP. Fix any FAIL before going on (the line says what's wrong). `WARN` or `SKIP` is fine for now—for example, CDM will show as skipped if you skipped step 5. See [Start here: `ofscraper doctor`](../faq/README.md#start-here-ofscraper-doctor).

## 7. Download

Run `ofscraper`, choose **Perform Action(s)**, then **Download content from a user**, and pick the creators. [Using Prompts](../using-the-scraper/using-prompts/README.md) walks through the menu. Files are saved under `Data/ofscraper` in your home folder unless you change `save_location` ([Placeholders](config-options/file-output-options/customizing-save-path.md)).

## Something went wrong?

1. Run `ofscraper doctor --online` and fix any FAIL.
2. Look for your error in the [FAQ](../faq/README.md).
3. Still stuck? Ask in the Discord help channel or open an issue, and include:
   * the output of `ofscraper doctor --online` (it never prints your login details)
   * the log file from `.config/ofscraper/logging/` ([Controlling Output/Logs](controlling-output.md#log)). Logs can contain creator names: send them privately, or remove the names first.
