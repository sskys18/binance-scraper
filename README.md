# Binance Futures Leaderboard Scraper

A Python command-line scraper for profile details, leaderboard statistics, and position rows shown on Binance's Futures Leaderboard user page. It uses Scrapling's `StealthyFetcher`; it is not an exchange API client or a trading bot.

## Inputs

The scraper needs an encrypted user ID (`encryptedUid`) from the leaderboard page. It does not require Binance API credentials. It reads the public page over the network and extracts the content available in the page's profile and positions table. Extracted statistic and position values are kept as page text, not converted into normalized numeric fields.

Install the pinned dependencies with Python and pip:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

`requirements.txt` pins `scrapling==0.3.1` and `schedule==1.2.1`.

## Scrape one user

`binance_scraper.py` accepts one required encrypted UID and an optional filename prefix:

```bash
python binance_scraper.py --uid ENCRYPTED_UID --output trader_1
```

Arguments:

| Argument | Required | Default | Purpose |
| --- | --- | --- | --- |
| `--uid` | Yes | None | Encrypted UID to scrape. |
| `--output` | No | `trader_data` | Output filename prefix, without an extension. Files are written in the current directory. |

The command writes `trader_1.json` and, when position rows were found, `trader_1_positions.csv`. The basic scraper does not create parent directories for the output prefix.

## Scrape multiple users or schedule runs

`advanced_scraper.py` accepts IDs directly, from a text file, or from both sources:

```bash
python advanced_scraper.py --uids UID_ONE UID_TWO --output-dir results
python advanced_scraper.py --uid-file uids.txt --output-dir results
python advanced_scraper.py --uids UID_ONE --output-dir results --schedule 6
```

A UID file contains one encrypted UID per line; blank lines are ignored. The advanced scraper removes duplicates and creates the output directory if it does not exist.

| Argument | Required | Default | Purpose |
| --- | --- | --- | --- |
| `--uids` | No | None | One or more encrypted UIDs. |
| `--uid-file` | No | None | Text file with one UID per line. |
| `--output-dir` | No | `data` | Directory for output files. |
| `--schedule` | No | None | Repeat scraping every N hours. A scheduled run executes once immediately, then repeats at the interval. |

If neither `--uids` nor `--uid-file` is supplied, the current script falls back to a UID embedded in its source. Pass the intended UID or file explicitly to avoid scraping an unintended profile. Press `Ctrl+C` to stop scheduled scraping.

An unscheduled run writes timestamped files in the output directory. A single UID produces `trader_data_<uid>_<timestamp>.json` and `trader_positions_<uid>_<timestamp>.csv`. Multiple UIDs produce `traders_data_<timestamp>.json` and `traders_positions_<timestamp>.csv`. Scheduled runs use the plural filenames. Timestamps use the local clock in `YYYYMMDD_HHMMSS` format.

## Outputs

JSON contains one user record with these fields:

- `encrypted_uid`: input UID.
- `timestamp`: time the scrape ran, in ISO format.
- `nickname`: extracted nickname, or `Unknown` when the page does not provide one.
- `stats`: mapping of statistic labels to displayed values.
- `positions`: list of rows with `symbol`, `entry_price`, `mark_price`, `pnl`, `roe`, and the position row's displayed `timestamp`.

For multiple users, the JSON output maps each UID to its user record. CSV contains one row per extracted position. The advanced multi-user CSV also includes `user_id` and `nickname` columns. A positions CSV is not written when no position rows are found. If the page request fails or the scraper cannot return a user record, the command prints an error and does not save that user's JSON.

The page selectors depend on Binance's current page structure. Site changes, unavailable pages, or rate limiting can result in missing or incomplete fields; the scraper does not guarantee a complete position history.

## Use responsibly

Respect Binance's terms, rate limits, and applicable privacy rules. Use encrypted UIDs and scrape only data you are authorized to access. The scripts include delays between user-page requests, but those delays do not guarantee that requests will be accepted.
