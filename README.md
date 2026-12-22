# PhoneDB scraper

Reads every device page on [phonedb.net](https://phonedb.net) and puts all the specs into one Excel file: 23,850 phones, tablets, watches and palmtops from 494 brands, from 1989 to October 2024, in 233 columns.

The code was written by hand in October 2024, without AI.

The kind of thing you can find in the data:

![Line chart: the share of smartphones with a 3.5 mm headphone jack rises from 8 percent in 2006 to nearly all in 2015 and falls to 35 percent in 2024](docs/headphone-jack.png)

## Ten pages at a time

Most of the time goes into waiting for the website, so the second version reads ten pages at once.

| | 200 devices |
| --- | --- |
| `slow.py`, one page after the other | 6 min 9 s |
| `app.py`, ten threads | 2 min 20 s |

At that speed all devices take about four and a half hours.

## Run it

You need [Python 3](https://www.python.org/downloads/).

1. Download this repo and open a terminal in its folder.
2. Install what it needs:
   ```
   pip install requests beautifulsoup4 pandas openpyxl
   ```
3. For a quick try, change `DATA_LIMIT` in `app.py` from `25000` to `60`.
4. Start it:
   ```
   python app.py
   ```

It writes `vvvv.xlsx` at the very end, so nothing is saved if you stop it early. If the website has changed since October 2024, the scraper may need changes too.

## What is where

| File | |
| --- | --- |
| `app.py` | the scraper |
| `slow.py` | the first version |
| `device_data.xlsx` | the result, 12 MB |

The data belongs to phonedb.net.
