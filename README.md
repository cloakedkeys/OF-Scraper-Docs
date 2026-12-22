# Welcome

OF-Scraper is a command-line tool that lets you download media from OnlyFans and Fansly and perform bulk actions like liking or unliking posts.

> ℹ️ **These are the docs for the cloakedkeys/OF-Scraper-Community fork.** They start from the upstream docs and add the fork's changes. See [Fork Changes](fork-changes.md) for the full list.

***

## Beginner's Guide

New to Python and the command line? Follow these steps in order. Run each command in **PowerShell** (Windows) or **Terminal** (macOS / Linux).

### 1. Install `uv`

`uv` installs OF-Scraper and Python together, so you don't have to install Python yourself. Follow the [uv installation guide](https://docs.astral.sh/uv/getting-started/installation/), then close and reopen your terminal.

### 2. Install OF-Scraper

```sh
uv tool install "ofscraper-community[ffmpeg]"
```

The `[ffmpeg]` part includes FFmpeg, which is needed for protected videos. If you get `ofscraper` not found, run `uv tool update-shell` and reopen your terminal. See [Install](installation/README.md) for other install methods.

### 3. Run it once

```sh
ofscraper
```

This creates your config folder (`.config/ofscraper` in your home folder — see [Config Location](getting-started/config-options/config-location.md)) and opens the menu. Press `Ctrl+C` to close it; you'll set up your login next.

### 4. Set up your login

Follow [Auth](getting-started/auth.md). [Logging in with your browser](getting-started/auth.md#log-in-with-your-browser) is the easiest.

### 5. Set up DRM keys *(optional)*

Protected (DRM) videos need two key files — see [CDM Setup](cdm-options/README.md). You can skip this for now; everything else downloads without it.

### 6. Check your setup

```sh
ofscraper doctor --online
```

Fix any `FAIL` line before moving on (it tells you what's wrong). `WARN` or `SKIP` is fine for now. See [Start here: `ofscraper doctor`](faq/README.md#start-here-ofscraper-doctor).

### 7. Start downloading

Run `ofscraper`, pick **Perform Action(s)** → **Download content from a user**, and choose your creators ([Using Prompts](using-the-scraper/using-prompts/README.md)). Files save under `Data/ofscraper` in your home folder unless you change `save_location` ([Placeholders](getting-started/config-options/file-output-options/customizing-save-path.md)).

### Something went wrong?

1. Run `ofscraper doctor --online` and fix any `FAIL`.
2. Check the [FAQ](faq/README.md).
3. Still stuck? Ask in Discord or open a GitHub issue with the output of `ofscraper doctor --online` (safe to share — it hides your login and keys) and the log file from `.config/ofscraper/logging/` ([Controlling Output/Logs](getting-started/controlling-output.md#log)).

***

## More Links

* [Requirements](installation/pre-install-guide/README.md#requirements) · [Install](installation/)
* [Getting Started and Settings](getting-started/) · [FAQ/Common Issues](faq/)

***

## Found a mistake in these docs?

Found a mistake, something out of date, or a page that doesn't make sense? Open an issue on [GitHub Issues](https://github.com/cloakedkeys/OF-Scraper-Community/issues) and say which page and what's wrong.
