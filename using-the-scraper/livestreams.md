---
description: Watch and record OnlyFans and Fansly livestreams from the terminal or the Live TUI dashboard
---

# Livestreams & Live TUI

OF-Scraper can watch and record livestreams—and automatically download new posts and messages as they arrive—on both **OnlyFans** and **Fansly**. You can run it headlessly from the command line (`ofscraper watch` or `ofscraper --live-watch`), or open the interactive **Watch / Live TUI** (**3. Watch** on the Home screen, `ofscraper watch --tui`, `ofscraper live_tui`, or `ofscraper live --tui`) to watch and control recordings in real time.

> ℹ️ **New in 3.20.0:** OnlyFans livestreams join directly and save straight to MP4—Playwright and Chromium are no longer needed, and both OnlyFans and Fansly streams are detected the moment they go live.

## Live TUI (`live_tui`)

`ofscraper live_tui` opens a live dashboard that monitors who is online and records streams as they start. It polls continuously by default.

<figure><img src="../.gitbook/assets/tui-live-dashboard.svg" alt="OF-Scraper Live TUI Dashboard showing active livestream recording, online creators, and toolbar controls"><figcaption><p>Live TUI dashboard monitoring and recording livestreams.</p></figcaption></figure>

```sh
# Watch all followed/subscribed creators (OnlyFans)
ofscraper live_tui

# Watch on Fansly
ofscraper --site fansly live_tui

# Watch specific creators only (shorthand also works: ofscraper live creator_one)
ofscraper live_tui -u creator_one,creator_two

# Check once, record anyone live right now, then exit
ofscraper live_tui --once
```

`live_tui` needs a normal interactive terminal (it cannot be combined with `--no-rich` or `--no-live`).

### What you see in the dashboard

* **Filters (`f`):** Cycles between **Online** (default — active streams, plus any failed streams), **Recording** (only streams currently being recorded), and **All** (every monitored creator, including offline creators and names that couldn't be looked up).
* **Search (`/`):** Filter the table by creator name or exact account ID. Press `Esc` to clear the search bar.
* **Missing & backed-off rows:** If a creator you added with `-u` or `u` can't be found, they show up under the **All** filter as `MISSING` (and `BACKOFF` after 3 misses). You can remove a typo row with `d` or by clicking `[Remove]`, or re-add a backed-off name with `u` to retry it right away.
* **Custom save paths:** By default, recordings save under `{sitename}/{model_username}/Livestreams/{model_username}_{date}_live`. You can change this with [`creator_options`, `live_options`, and `type_options`](../getting-started/config-options/file-output-options/README.md#livestream-per-type-and-per-creator-overrides-creator_options-type_options-live_options).

### Live TUI keyboard shortcuts

| Key | Action |
|---|---|
| `p` | Poll now |
| `Space` | Pause or resume automatic polling |
| `w` | Toggle watching all followed/subscribed creators |
| `u` | Add a creator to watch (by username or account ID) |
| `d` | Remove the highlighted creator from the table |
| `a` | Start recording all online streams (up to the slot limit) |
| `s` / `r` | Stop / resume recording the highlighted creator |
| `Shift+S` | Stop all active recordings |
| `v` | Watch the highlighted stream in VLC (requires VLC installed) |
| `+` / `-` | Increase or decrease the max simultaneous recordings |
| `c` | Toggle live chat capture (OnlyFans subtitles + tip totals, or Fansly `.jsonl`) |
| `o` | Open the highlighted creator's recording folder |
| `f` | Cycle filter (**Online** / **Recording** / **All**) |
| `/` | Search creators by name or account ID (`Esc` to close) |
| `x` | Clear ended rows from the table |
| `q` | Quit gracefully (lets active recordings finish closing cleanly) |
| `Ctrl+X` | Stop recordings and quit immediately |

## Watch mode (`ofscraper watch`)

`ofscraper watch` is the shortest way to monitor creators for **new posts**, **new messages**, and **livestreams** in one command on both OnlyFans and Fansly:

```sh
# Watch all active creators for new posts, messages, and livestreams
ofscraper watch

# Watch specific creators for new posts and messages only (skip livestreams)
ofscraper watch creator_one creator_two --areas posts,messages

# Watch on Fansly and scan for new posts/messages every 15 minutes
ofscraper --site fansly watch --watch-interval 15

# Open the interactive Live TUI dashboard while watching
ofscraper watch --tui
```

* **`--areas` / `--watch-areas`:** Choose any combination of `posts` (alias `timeline`), `messages`, and `live` (alias `livestreams`). `ofscraper watch` defaults to `posts,messages,live`; with `--live-watch`, omitting `--watch-areas` watches livestreams plus any configured `--download-new` areas.
* **New content only:** Only posts and messages published or sent from when Watch starts (with a 5-minute clock-skew margin) are downloaded, along with posts that newly unlock. Older backlog is not downloaded.
* **How detection works:** OnlyFans uses a real-time socket; Fansly runs periodic scans controlled by `--watch-interval` (default `30` minutes). Use `-mt` / `--mediatype` (for example `-mt videos,images`) to limit which media types are downloaded.

## Headless livestream & watch commands

You can also run headless watching directly from the main `ofscraper` command:

| Option | What it does |
|---|---|
| `--live` | Record anyone in your selection who is live right now, then continue |
| `--live-watch` | Keep polling and recording streams (runs alongside `--daemon` if both are set) |
| `--live-interval` | Seconds between polls in `--live-watch` / `live_tui` (minimum `10`, default `60`) |
| `--live-jitter` | Random extra seconds added to each poll interval (default `10`; `0` disables jitter) |
| `--live-max` | Max livestreams recorded at the same time (minimum `1`, default `2`) |
| `--live-chat` | Save live chat alongside recordings (OnlyFans comments & running tip totals as subtitles, plus tips/goals/viewers in the database; Fansly chat as `.jsonl`) |
| `--live-view` | Open each active stream in VLC while it records (requires VLC; overlays OnlyFans chat when combined with `--live-chat`) |
| `--download-new <creators>` | *(With `--live-watch` / `ofscraper watch`)* Comma- or space-separated usernames (or `all`) whose new posts, messages, and newly unlocked posts are downloaded as they arrive (OnlyFans real-time socket; Fansly periodic scan) |
| `--watch-areas <areas>` | *(With `--live-watch` / `ofscraper watch`)* Areas to watch: `posts`, `messages`, `live` (also accepts `timeline` / `livestreams`). Only content from when watching starts (with a 5-minute clock-skew margin) and newly unlocked posts are downloaded |
| `--watch-interval <minutes>` | *(Fansly, with `--live-watch` / `ofscraper watch`)* Minutes between periodic new-post/message scans (minimum `1`, default `30`) |
| `--mark-read <creators>` | *(OnlyFans, with `--live-watch`)* Comma- or space-separated usernames whose chats are marked as read as messages arrive |
| `--refresh-users` | Re-fetch your creator list during long watch sessions |

The `--download-new` and `--mark-read` creator lists can also be changed in `config.json` (`live_options.download_new` and `live_options.mark_read`) without restarting the watcher.

Recordings save as MP4 (with `.json` metadata on Fansly, and subtitle files when `--live-chat` is enabled on OnlyFans). If a stream drops briefly, OF-Scraper waits and recovers cleanly. Stopping a run (`Ctrl+C`, `SIGTERM`, or `q`) closes active recordings cleanly so everything recorded so far is kept.

## Keep the watcher running (Docker or Linux)

`--live-watch` is designed to stay running in the background until you stop it. Start it once and let Docker or Linux (`systemd`) automatically restart it if it ever stops — don't schedule it with `cron`, because cron would start a new copy every time it runs.

Before setting this up, make sure you have already logged in once so your `auth.json` is saved. The commands below include `--auth-fail` (quit instead of waiting for interactive input if your login expires) and `--no-rich --output normal` (plain log output that works cleanly in background logs).

### With Docker Compose

In your `docker-compose.yml`, replace the `command:` line in your `ofscraper` service with the lines below, then run `docker compose up -d`:

```yaml
    command: ["ofscraper", "--live-watch", "--auth-fail", "--no-rich", "--output", "normal"]
    restart: unless-stopped
    stop_grace_period: 1m # gives OF-Scraper up to 1 minute to finish saving a recording
```

> ℹ️ **OnlyFans livestreams in Docker:** As of 3.20.0, OnlyFans livestreams no longer need a browser and save cleanly on Docker's default `SIGTERM` stop signal. (If you are still on 3.19.0 or older, add `stop_signal: SIGINT` and upgrade to 3.20.0+ for OnlyFans streams.)

### On Linux with systemd

If you run OF-Scraper directly on Linux without Docker, you can run it as a background service that starts automatically and restarts if it crashes:

1. Find where `ofscraper` is installed by running `which ofscraper` in your terminal.
2. Create the user services folder if it doesn't exist yet:

   ```sh
   mkdir -p ~/.config/systemd/user
   ```

3. Save the text below as `~/.config/systemd/user/ofscraper-watch.service`. If `which ofscraper` printed a different path than `~/.local/bin/ofscraper`, replace `%h/.local/bin/ofscraper` with that path (`%h` stands for your home folder):

   ```ini
   [Unit]
   Description=OF-Scraper livestream watcher

   [Service]
   ExecStart=%h/.local/bin/ofscraper --live-watch --auth-fail --no-rich --output normal
   Restart=always
   RestartSec=60
   # Exit code 3 means your login expired — stop restarting until you log in again
   RestartPreventExitStatus=3
   KillSignal=SIGINT
   KillMode=mixed

   [Install]
   WantedBy=default.target
   ```

4. Enable and start the service:

   ```sh
   systemctl --user daemon-reload                 # load the new service file
   systemctl --user enable --now ofscraper-watch  # start it now and on future logins
   loginctl enable-linger                         # keep it running after you log out
   ```

### Also run regular scrapes on a schedule

Want the same background service to run a regular download every 3 hours while watching for livestreams? Add `--daemon 180` along with your usual download options — for example, `--daemon 180 --action download --username ALL --posts all`.

## How polling and creator lookup work

* **Creator list is resolved once per watch session** (unless `--refresh-users` is set), instead of re-fetching your full subscription list on every poll.
* **Missing names back off automatically:** If a creator name can't be found, OF-Scraper retries it 3 times, then backs off to checking once every 10th poll.
* **Individual vs. list checks (OnlyFans):** Up to `OFSC_LIVE_INDIVIDUAL_MAX` (default `10`) creators given with `-u` or `--user-list` are checked one by one. Above that limit, each poll reads the subscription list once instead and checks any unsubscribed `-u` creators in turns.
* **Fansly lists:** `--user-list` and `--black-list` work with both OnlyFans and Fansly lists (as of 3.20.0).

## Livestream environment variables

You can tune polling concurrency, jitter, and retries with environment variables. Both the `OFSC_` prefix and the bare key name are accepted (see [Environment defaults](../reference/env.md) for the full list):

| Variable (`OFSC_*` / Bare) | Default | Minimum | What it controls |
|---|---|---|---|
| `OFSC_LIVE_CHECK_CONCURRENCY` / `LIVE_CHECK_CONCURRENCY` | `5` | `1` | Max creator status checks run at the same time |
| `OFSC_LIVE_INDIVIDUAL_MAX` / `LIVE_INDIVIDUAL_MAX` | `10` | `0` | Max OnlyFans `-u` creators checked one by one before switching to a subscription-list poll |
| `OFSC_LIVE_JITTER` / `LIVE_JITTER` | `10` | `0` | Max random jitter (seconds) added to the poll interval (`--live-jitter` overrides this for one run) |
| `OFSC_LIVE_MAX_FAILURES` / `LIVE_MAX_FAILURES` | `3` | `1` | Consecutive failed recovery attempts before stopping a Fansly recording |

### Setting these values

You can pass them in your shell for one run:

```sh
OFSC_LIVE_CHECK_CONCURRENCY=3 OFSC_LIVE_JITTER=5 ofscraper live_tui
```

Or put them in a `.env` file and point `advanced_options.env_files` in `config.json` (or `--env-files`) at it:

```env
OFSC_LIVE_CHECK_CONCURRENCY=3
OFSC_LIVE_JITTER=5
```

```sh
ofscraper live_tui --env-files /path/to/live.env
```
