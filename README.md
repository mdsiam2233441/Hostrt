# OTT Downloader Bot

Admin-controlled Telegram bot that notifies subscribers about new OTT episodes/movies
(ZEE5, JioHotstar, Sony LIV, SunNXT, Dangal Play, Moj TV).

## Files
- `main.py` - the whole bot (Python 3.8+, no pip install needed)
- `.env.example` - copy to `.env` and fill in
- `Procfile` - start command for Railway / Heroku-style hosts
- `requirements.txt` - empty (standard library only)
- `.gitignore` - keeps `.env` and `bot.db` out of GitHub

## Run locally
1. Copy `.env.example` to `.env`, set `BOT_TOKEN` and `ADMIN_IDS`
2. `python main.py`

## Deploy on Railway
1. Upload these files to a **Private** GitHub repo
2. Railway: New Project -> Deploy from GitHub repo
3. Variables tab: add `BOT_TOKEN`, `ADMIN_IDS` (and any others from `.env.example`)
4. Optional but recommended: add a Volume mounted at `/data` and set `DB_PATH=/data/bot.db`
   so users, subscriptions and tracked links survive redeploys
5. Start command: `python main.py` (the Procfile already sets it)

Never commit your real bot token. If it leaks, run `/revoke` in @BotFather.
