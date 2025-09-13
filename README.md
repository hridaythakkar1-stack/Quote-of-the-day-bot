# Quote of the Day Bot

A simple bot that delivers a daily inspirational quote.

## Features
- Stores quotes in a local SQLite database (`quotes.db`)
- Retrieves and sends one quote each day
- Can be scheduled using cron or shell script (`run_daily_quote.sh`)

## Requirements
- Python 3.x
- SQLite

## Usage
1. Clone this repository
2. Run the bot:
   ```bash
   python3 quote_bot.py
   ```
3. (Optional) Schedule the `run_daily_quote.sh` with cron to send a daily quote automatically.

---
Made with ❤️
