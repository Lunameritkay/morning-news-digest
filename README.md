# morning-news-digest

> Scrapes Finance & AI news every morning at 8am and opens a beautiful digest in Chrome. Zero dependencies — pure Python stdlib.

![](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)

## What it does

1. Pulls headlines from RSS feeds (Yahoo Finance, Bloomberg, FT, TechCrunch, VentureBeat, The Verge…)
2. Builds a dark-mode HTML digest page
3. Opens it automatically in Google Chrome

## Usage

```bash
# Run once right now
python3 digest.py

# Schedule for 8am every day (macOS/Linux)
bash schedule_8am.sh
```

### Windows (Task Scheduler)
1. Open Task Scheduler → Create Basic Task
2. Trigger: Daily at 8:00 AM
3. Action: Start a program → `python.exe` with argument `C:\path\to\digest.py`

## Feeds included

**Finance:** Yahoo Finance, Investing.com, Bloomberg Markets, Financial Times  
**AI & Tech:** TechCrunch, VentureBeat AI, The Verge, AI Weekly

To add your own feeds, edit the `FEEDS` dict at the top of `digest.py`.

## Output

Opens `digest.html` in Chrome — a dark-mode card grid showing up to 20 articles per category, each linking to the original source.

## Requirements

Python 3.10+, no pip installs needed.

## License

MIT
