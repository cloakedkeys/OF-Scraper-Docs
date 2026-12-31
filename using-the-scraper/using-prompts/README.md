---
description: Using the full-screen interactive app and prompts
---

# Using Prompts

Running `ofscraper` with no arguments opens the full-screen interactive app (added in 3.20.0). You can navigate every screen with your **mouse**, **arrow keys**, `Tab`, or keyboard shortcuts.

```sh
ofscraper
```

> ℹ️ **Running over a basic terminal or with `--no-rich`?** OF-Scraper falls back to the classic line-by-line prompt menus automatically.

***

## Home screen

* **First launch (no login yet):** `ofscraper` opens on the **Home** screen below so you can open **6. Settings & Auth** and sign in.
* **Once logged in:** `ofscraper` opens straight into **1. Scrape** (**Run Builder**) so you can start downloading right away. Click **`← Main Menu`** (or press `Esc`) to return to the **Home** screen, or press `?` anywhere for keyboard shortcuts. *(Prefer always starting on the Home screen? Turn off **Start in Scrape** / `advanced_options.start_in_scrape` in Settings.)*

<figure><img src="../../.gitbook/assets/tui-home.svg" alt="OF-Scraper Home screen showing the 6 navigation cards and status bar"><figcaption><p>Home screen: quick access to all 6 workspaces plus site and profile switching.</p></figcaption></figure>

| Key | Card | What it opens |
|---|---|---|
| `1` | **1. Scrape** | Visual **Run Builder** to pick creators, areas, actions, filters, and saved presets |
| `2` | **2. Check Mode** | Interactive media browser table ([Content Check Modes](../../content-check-modes/README.md)) |
| `3` | **3. Livestreams** | Live stream watcher and recorder dashboard ([Livestreams & Live TUI](../livestreams.md)) |
| `4` | **4. Manual URLs** | Paste individual post, message, or media URLs ([Scraping Individual Posts or Media](../scraping-individual-posts-or-media.md)) |
| `5` | **5. Tools & Doctor** | Health checks (`doctor`), library verification, ad scanner, and maintenance utilities |
| `6` | **6. Settings & Auth** | Tabbed **Settings & Auth** editor (`config.json`, `auth.json`, live path preview, and profiles) |

Global shortcuts on the Home screen:

* `s` — Switch active site (**OnlyFans** or **Fansly**) for this session or as the profile default
* `p` — Switch active profile
* `r` — Refresh the creators list
* `t` — Toggle colour theme
* `?` — Show keyboard shortcuts
* `q` / `Esc` — Go back or quit

***

## Run Builder & Run Monitor

Open **1. Scrape** (`1`) to configure a download, metadata, or like/unlike run without memorizing flags:

<figure><img src="../../.gitbook/assets/tui-run-builder.svg" alt="Run Builder screen showing creator list, content areas, actions, CLI command preview, and Run button"><figcaption><p>Run Builder: filter creators with <code>/</code>, toggle with <code>Space</code> or click, and press <code>Ctrl+R</code> (or click <strong>Run</strong>) to start.</p></figcaption></figure>

* Press `/` to search creators, `Space` (or click) to tick them, and choose your actions, areas, media types, and optional date range.
* Check the live CLI command preview above the buttons — click **Copy Cmd** to copy it for scripts, or **Save Preset** to reuse it later (`ofscraper run <name>`).
* Click **Dry Run** to preview what would happen without downloading, or click **Run** (`Ctrl+R`) to launch the **Run Monitor**:

<figure><img src="../../.gitbook/assets/tui-run-monitor.svg" alt="Run Monitor screen showing progress bar, per-creator table, and Pause/Skip/Cancel buttons"><figcaption><p>Run Monitor: live transfer progress, failed-item review, and filtered logs.</p></figcaption></figure>

While a run is active, you can **Pause/Resume** (`p`), **Skip Creator** (`s`), **Cancel Run** (`c`), inspect the **Failed** and **Logs** tabs, or click **Retry Failed** once the run finishes.

***

## Settings, Auth & Profiles

Open **6. Settings & Auth** (`6`) to edit `config.json`, preview your folder/filename templates live, manage authentication, and switch or create profiles across tabs (**General**, **Paths & Per-Creator**, **Downloads**, **Livestreams**, **Logging**, **Scripts**, **Advanced**, and **Auth & Profiles**). Press `/` to search across every setting tab, and `Ctrl+S` (or click **Save**) to save changes.

<figure><img src="../../.gitbook/assets/tui-settings-auth.svg" alt="Settings and Auth screen showing the Auth and Profiles tab"><figcaption><p>Auth &amp; Profiles tab: Browser Login, Manual Edit, Test Connection, and profile management.</p></figcaption></figure>

* **Browser Login** opens a temporary browser window so you can log in normally and save cookies automatically ([Auth](../../getting-started/auth.md#log-in-with-your-browser)).
* **Profiles:** each profile holds its own account, auth file, and optional `site.json`, so multiple accounts (or OnlyFans + Fansly) stay separate.

***

## Tools & Diagnostics

Open **5. Tools & Doctor** (`5`) to run offline/online **Doctor & Health** checks, verify your library, run maintenance tools (such as scanning for ads or importing OF-DL history — always with a safe preview before applying changes), or download **Manual URLs**.

<figure><img src="../../.gitbook/assets/tui-tools.svg" alt="Tools and Diagnostics screen showing Doctor, Verify Library, Maintenance Tools, and Manual URLs tabs"><figcaption><p>Tools &amp; Diagnostics: run health checks and maintenance tools without leaving the app.</p></figcaption></figure>

***

## Going back and stopping

* **Esc** cancels the current dialog or returns to the previous screen without saving unsaved changes.
* **Ctrl+C once** stops the current downloads or scan without quitting. From a command-line run it exits with status `130`, and `--daemon` shuts down cleanly. Unfinished downloads keep their `.part` files and resume on the next run.
* **Ctrl+C a second time** quits immediately.
* Livestream recordings (OnlyFans and Fansly) close cleanly when stopped so everything recorded so far is kept.
