# FAQ/Common Issues

## Start here: `ofscraper doctor`

Before anything else, run:

```sh
ofscraper doctor --online
```

It checks your setup in a few seconds and says what to fix: which install is running (and whether `ofscraper` on your PATH is a different one), `config.json`, your auth file and login, FFmpeg, the DRM key files, the save and temp folders, free space, the database, and your OnlyFans subscription count. Each line is `PASS`, `WARN`, `FAIL` or `SKIP`.

* `ofscraper doctor` without `--online` doesn't connect or change anything. Use it if you can't log in yet.
* `--online` also logs in and starts the scraper as a run does, so it can update `config.json` and create folders, just like a normal run.
* It's in OF-Scraper 3.18.1 and newer.

**Asking for help?** Paste the full output of `ofscraper doctor --online` into your GitHub issue or Discord message. It's safe to share: it never shows your auth values, passwords or keys, and it replaces your home folder and username with `~` and `<user>`. Add a debug log too if asked (see [Something is not working](http-errors-and-fansly.md#something-is-not-working)).

***

Common problems and quick answers, grouped by topic:

* [Login & Auth](login-and-auth.md): auth errors, "Double check auth info", "No accounts found", status down, and 403s from a VPN, VPS, IP change or internet provider.
* [Missing Posts & Models](missing-posts-and-models.md): missing posts or messages, model count mismatches, locked content, and `--scrape-paid`.
* [Downloads & Files](downloads-and-files.md): leftover `tempvideo`/`tempaudio` files, false "failed" counts, filename collisions, recurring skips, and network drives.
* [Install, FFmpeg & CDM](install-ffmpeg-and-cdm.md): `ofscraper` not found, FFmpeg paths and shared-library errors, CDM issues, errors after an update, and old 3.14.7 update prompts.
* [HTTP Errors & Fansly](http-errors-and-fansly.md): 404, 409, and 429 responses, slow requests, collecting debug logs, and Fansly issues.
