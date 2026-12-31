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

## 3. Open OF-Scraper

```sh
ofscraper
```

This creates your config folder (`.config/ofscraper` in your home folder — see [Config Location](config-options/config-location.md)) and opens the full-screen interactive app. You can navigate it with your **mouse**, **arrow keys**, or **number keys (`1`–`6`)**, press `?` for shortcuts, and press `Esc` or `q` to go back.

<figure><img src="../.gitbook/assets/tui-home.svg" alt="OF-Scraper 3.20 Home screen showing Scrape, Check Mode, Livestreams, Manual URLs, Tools and Doctor, and Settings and Auth cards"><figcaption><p>The OF-Scraper Home screen. Once your login is set up, running <code>ofscraper</code> opens straight into <strong>1. Scrape</strong> (press <code>Esc</code> to return here).</p></figcaption></figure>

## 4. Set up your login

The easiest way is **Browser Login**, right inside the app:

1. Open **6. Settings & Auth** (key `6`) and select the **Auth & Profiles** tab. (If no login is saved yet, clicking **1. Scrape** takes you straight there. Using Fansly? Press `s` first to switch sites.)
2. Click **Browser Login** and pick a browser you already have installed (Chrome, Edge, Brave, Firefox, or Safari on macOS).
3. Log in to OnlyFans (or Fansly) in the window that opens, finish any 2FA check, then close the browser window. Within a few seconds, the top bar updates to **Auth: Configured** (you can also click **Test Connection** to verify).

<figure><img src="../.gitbook/assets/tui-settings-auth.svg" alt="Settings and Auth screen on the Auth and Profiles tab showing Browser Login, Manual Edit, and Test Connection buttons"><figcaption><p>Auth &amp; Profiles tab in Settings &amp; Auth.</p></figcaption></figure>

Running in Docker or on a server without a screen? Use one of the other methods in [Auth](auth.md) (or [Fansly](../fansly.md#fansly-auth) for Fansly).

## 5. Set up DRM keys *(optional)*

Protected (DRM) videos need two key files. Follow [CDM Setup](../cdm-options/README.md). You can skip this step for now: everything else downloads without it.

## 6. Check your setup

Press `Esc` (or click **Close**) to return to the Home screen, then open **5. Tools & Doctor** (key `5`) → **Doctor & Health** → **Run Online Check** — or run from your terminal:

```sh
ofscraper doctor --online
```

Each line says `PASS`, `WARN`, `FAIL` or `SKIP`. Fix any `FAIL` before going on (the line says what's wrong). `WARN` or `SKIP` is fine for now—for example, CDM keys show as `SKIP` or `WARN` if you skipped step 5. See [Start here: `ofscraper doctor`](../faq/README.md#start-here-ofscraper-doctor).

## 7. Download

Open the **Run Builder** (press `Esc` to return to the Home screen and press `1` for **1. Scrape** — or just run `ofscraper` again, which opens straight here once you're logged in):

1. Tick the creators you want (`Space` or click), or press `/` to search.
2. Choose the areas to download (`Timeline`, `Messages`, `Stories`, and so on).
3. Click **Run** (or press `Ctrl+R`; click **Dry Run** to preview without downloading).

<figure><img src="../.gitbook/assets/tui-run-builder.svg" alt="OF-Scraper Run Builder screen showing creator selection, content areas, CLI command preview, and Run button"><figcaption><p>Run Builder: pick creators, content areas, and filters, then click <strong>Run</strong> (or <strong>Copy Cmd</strong> to copy the matching terminal command).</p></figcaption></figure>

While it downloads, the **Run Monitor** shows live progress, per-creator counts, and controls to pause, skip a creator, cancel, or retry failed items:

<figure><img src="../.gitbook/assets/tui-run-monitor.svg" alt="OF-Scraper Run Monitor showing overall progress bar, per-creator status table, and Pause, Skip, Cancel controls"><figcaption><p>Run Monitor: live progress, failed-item review, and logs.</p></figcaption></figure>

Prefer a quick terminal command? Pass one or more creator usernames straight to `download` (or `ALL` to download from everyone you follow):

```sh
ofscraper download creator_one creator_two
```

See [Using Prompts](../using-the-scraper/using-prompts/README.md) for a walkthrough of every screen, or [Basic Automation with command-line](../using-the-scraper/batch-scraping-and-bot-actions/README.md) for command-line shortcuts and presets. Files save under `Data/ofscraper` in your home folder (`C:\Users\<you>\Data\ofscraper` on Windows, `~/Data/ofscraper` on macOS/Linux) unless you change `save_location` ([Placeholders](config-options/file-output-options/customizing-save-path.md)).

## Something went wrong?

1. Run `ofscraper doctor --online` and fix any FAIL.
2. Look for your error in the [FAQ](../faq/README.md).
3. Still stuck? Ask in the Discord help channel or open an issue, and include:
   * the output of `ofscraper doctor --online` (it never prints your login details)
   * the log file from `.config/ofscraper/logging/` ([Controlling Output/Logs](controlling-output.md#log)). Logs can contain creator names: send them privately, or remove the names first.
