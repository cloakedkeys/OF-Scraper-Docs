# Missing Posts & Models

## Missing Post

Some creators delete content, which prevents OF-Scraper from accessing it.

***

## Some messages or new posts are missing

A bug that skipped messages when using `--after` is fixed in 3.15.0. Update, then run again. To rescan a date range, add `--after YYYY-MM-DD`. Add `--force-all` as well if you want files you already have downloaded again.

***

## Number of users doesn't match account number

See [upstream issue #224](https://github.com/datawhores/OF-Scraper/issues/224#issuecomment-1757367312).

Each page request asks the API for 10 names, but fewer than 10 are often returned.

### Example

Account: 400 total subscriptions.

* **Active accounts:** More accurate, though it updates on a schedule and can be slightly off until synchronisation runs.
* **Expired and `ALL`:** Significantly affected by expired subscriptions. As OnlyFans steps through offsets `[0, 10, 20, 30, ..., 390]`, some offsets return fewer than 10 entries, reducing the final count.

***

## Missing Models

Before opening an issue, make sure you're on the latest version.

***

## Can this download locked content

Yes, if it was unlocked before.

***

## My subscription expired: can I still download what I bought

Yes. Posts and messages you paid for stay available even after your subscription ends.

**Option 1 — Download from one creator (recommended):**

Run this command (replace `creator_name` with the creator's username) to open a table of everything you bought from them and choose what to download:

```sh
ofscraper paid_check --username creator_name --force
```

`--force` tells OF-Scraper to fetch a fresh list from OnlyFans instead of showing an older saved list. See [Paid Check Mode](../content-check-modes/README.md#paid-check-mode) for how to pick items from the table.

**Option 2 — If something is still missing (or the creator deleted their account):**

First check the **Purchased** page on OnlyFans in your browser to make sure the item is still there. If it is, you can scan your whole Purchased page:

```sh
ofscraper --action download --scrape-paid
```

Note that `--scrape-paid` checks and downloads purchases from **every** creator on your Purchased page, not just one.

***

## Scrape entire paid page or `--scrape-paid`: should I do it

This depends on how much content you've purchased.

#### Does the regular scraper get purchased content?

Yes. When you include `purchased`, OF-Scraper scans purchased content for the selected creators by looking up their usernames on the purchases page.

#### Then why the prompt

Creators with deleted accounts have no username to look up, so scanning the entire purchases page is the only way to find their purchases.

#### When would you use it

Use it for your initial scan, or if you run scans infrequently.

#### When would you not use it

If you run frequent scans (such as daily), you can leave it off for most runs.
