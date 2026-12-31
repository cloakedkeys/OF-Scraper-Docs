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

### 3. Open OF-Scraper

```sh
ofscraper
```

This creates your config folder (`.config/ofscraper` in your home folder — see [Config Location](getting-started/config-options/config-location.md)) and opens the full-screen interactive app. You can use your **mouse**, **arrow keys**, or **number keys (`1`–`6`)**, and press `Esc` to go back.

<figure><img src=".gitbook/assets/tui-home.svg" alt="OF-Scraper 3.20 Home screen"><figcaption><p>The OF-Scraper Home screen. Once your login is set up, <code>ofscraper</code> opens straight into <strong>1. Scrape</strong> (press <code>Esc</code> to return here). See the <a href="getting-started/beginners-guide.md">Beginner's Guide</a> for a full visual walkthrough.</p></figcaption></figure>

### 4. Set up your login

Open **6. Settings & Auth** (key `6`) → **Auth & Profiles** → **Browser Login**, pick a browser you already have installed, log in, and close the browser window. Wait a few seconds until the top bar says **Auth: Configured** (for Fansly, press `s` first to switch sites). See [Auth](getting-started/auth.md#log-in-with-your-browser) for details and headless/Docker alternatives.

### 5. Set up DRM keys *(optional)*

Protected (DRM) videos need two key files — see [CDM Setup](cdm-options/README.md). You can skip this for now; everything else downloads without it.

### 6. Check your setup

Press `Esc` to return to the Home screen and open **5. Tools & Doctor** (key `5`) → **Doctor & Health** → **Run Online Check**, or run in your terminal:

```sh
ofscraper doctor --online
```

Fix any `FAIL` line before moving on (it tells you what's wrong). `WARN` or `SKIP` is fine for now. See [Start here: `ofscraper doctor`](faq/README.md#start-here-ofscraper-doctor).

### 7. Start downloading

Open **1. Scrape** (key `1`) in the app to pick creators and areas in the **Run Builder** and click **Run** ([Using Prompts](using-the-scraper/using-prompts/README.md)), or run a quick command from your terminal (replace `creator_one` with a username, or use `ALL` for everyone you follow):

```sh
ofscraper download creator_one
```

Files save under `Data/ofscraper` in your home folder (`C:\Users\<you>\Data\ofscraper` on Windows, `~/Data/ofscraper` on macOS/Linux) unless you change `save_location` ([Placeholders](getting-started/config-options/file-output-options/customizing-save-path.md)).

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
