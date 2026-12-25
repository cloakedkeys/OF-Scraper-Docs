# Scraping Individual Posts or Media

***

## Scraping content from timeline post

1. Click `...` and select **Copy link to post**:

   ![image](https://github.com/datawhores/OF-Scraper/assets/67020411/84a87986-36ef-4d75-a9d9-10d7b572419a)

2. Run manual mode with the copied link:

   ```sh
   ofscraper manual --url copied_link
   ```

   Or pass the post ID directly:

   ```sh
   ofscraper manual --url postid
   ```

Manual mode downloads again even if the file is already in the database.

***

## Scraping content from purchase page

1. Click `...` and select **Copy link to message**:

   ![image](https://github.com/datawhores/OF-Scraper/assets/67020411/74cebb3f-c0e4-4cbb-b2f7-18b52e2a98a6)

2. Run manual mode with the copied link:

   ```sh
   ofscraper manual --url copied_link
   ```

***

## Scraping a free message

Free messages don't appear on your Purchased page, so there is no **Copy link to message** button for them. Instead, open the creator's messages in a table and pick the message you want:

1. Open the creator's message table using either option:
   * **From the menu:** run `ofscraper`, then choose **Perform Action(s)** → **Browse and pick media (check table)** → pick the creator → **Messages**.
   * **From the command line** (replace `creator_name` with the creator's username):

     ```sh
     ofscraper msg_check --url creator_name
     ```

2. Find the message in the table, click its **Download Cart** cell to mark it as `[added]`, and click **`>> Send Downloads to OF-Scraper`** (see [Scraping Individual Media](#scraping-individual-media) below for screenshots).

Don't see a very recent message? OF-Scraper saves the message list for a few days so it loads faster. Add `--force` to refresh it from OnlyFans:

```sh
ofscraper msg_check --url creator_name --force
```

**Optional (manual link):** If you already know the creator's numeric ID and the message ID, you can build the link yourself and pass it to manual mode:

```sh
ofscraper manual --url "https://onlyfans.com/my/chats/chat/CREATOR_ID/?firstId=MESSAGE_ID"
```

***

## Advanced

Check `get_info` in `manual.py` to see the full range of URL formats accepted by manual mode.

### Manual mode options

```sh
ofscraper manual [options]
```

* **Sources:** give exactly one of `--url` (`-u`), one or more URLs separated by spaces or commas, or `--file` (`-f`), a file with one URL or post ID per line.
* **`--force` (`-fo`):** fetches the post information from the API again instead of using the cache.
* **Text:** `--text` (`-tn`) downloads text alongside the media tied to it, and `--text-only` (`-tp`) downloads only text. They can't be used together.

The full list is under [`manual`](../reference/cli.md#manual) in Command-line options.

***

## Scraping Individual Media

1. **Run a content check mode:** See [Content Check Modes](../content-check-modes/).
2. **Select rows to download:** Click a row's **Download Cart** cell, or use the cart keys `a`, `e`, or `u`. (`;` and `'` copy the highlighted cell's value into that column's filter.)
   * Only unlocked media can be added; rows showing `Not Unlocked` or `Unknown` can't be added.
   * Media marked for download shows `[added]`.

   ![image](https://github.com/datawhores/OF-Scraper/assets/67020411/48e3badd-5502-480b-aeaa-04d58c769dd1)

3. **Click `>> Send Downloads to OF-Scraper`:**

   ![image](https://github.com/datawhores/OF-Scraper/assets/67020411/9727c122-73ea-4043-850a-4d4fe0ffbf33)

   Download progress updates in the console:

   ![image](https://github.com/datawhores/OF-Scraper/assets/67020411/9d0748b2-c036-4b7f-91c0-499b78a808e1)

4. **Finished downloads show `[downloaded]`:**

   ![image](https://github.com/datawhores/OF-Scraper/assets/67020411/7ae553c7-94d1-4a03-a44f-83fd056b80f9)

To download an item again, click a `[downloaded]`, `[failed]`, `[stopped]`, or `[skipped]` cell once; it goes back to `[added]`.

| Status | Meaning |
|---|---|
| `[added]` | Content is ready to be added to the queue |
| `[downloading]` | Content is added to the queue and will be downloaded |
| `[downloaded]` | Content was downloaded and post-processing succeeded |
| `[failed]` | Content wasn't downloaded or post-processing failed |
| `[stopped]` | Stopped with `Ctrl+X` |
| `[skipped]` | Skipped by the size limits or a skip script, and not recorded as downloaded |

Rows still waiting when you press **Stop** go back to `[added]`. Rows showing `Not Unlocked` or `Unknown` can't be added.

### Good things to know

* Downloads start within about a second of pressing `>> Send Downloads to OF-Scraper`.
* Since there isn't a progress bar, enabling debug mode can help track progress.
* You can click the table to add more downloads at any time; entries marked `[downloading]` can't be modified.
* Sorting and filtering remain available while downloading.
