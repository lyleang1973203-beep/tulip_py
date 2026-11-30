# CREATOR OS V4 (single file: bot.py)

One Telegram bot, one supergroup with 10 department topics, one Central Manager. Free-first: Groq and Gemini are optional (free tiers with rate limits); the bot works without any AI key.

## Files
| File | Purpose |
|---|---|
| `bot.py` | the whole app (code + knowledge data embedded) |
| `requirements.txt` | Python packages |
| `Dockerfile` | Python 3.12 + ffmpeg (clip cutting, quality checks) |
| `railway.json` / `Procfile` | Railway start settings |
| `.env.example` | all variables (copy to `.env` locally, or paste into Railway Variables) |

## Run locally
```
pip install -r requirements.txt
cp .env.example .env      # fill BOT_TOKEN and OWNER_ID at least
python bot.py
```
Local paths: set `DATABASE_PATH=./data/creator_os.db` and `MEDIA_STORAGE_PATH=./data/media`.

## Deploy on Railway
1. Push these files to a private GitHub repo and create a Railway project from it.
2. Variables -> RAW Editor -> paste your `.env` values.
3. Add a **Volume** mounted at `/data` (without it the database is lost on every redeploy).
4. Keep **1 replica** only (two instances on one bot token conflict).
5. Update the code later by replacing `bot.py` only. Settings, topics, reminders live in `/data` and are kept.

## First setup in Telegram
1. Create a group, turn **Topics** ON, add the bot as **admin** with **Manage Topics**.
2. In the group send `/settopic` once: it creates and saves all 10 topics.
3. Private chat: `/start`.

## Commands
`/start` `/menu` `/cancel` `/help` `/ask` `/ai <text>` `/settopic` `/bind <DEPT>` `/unbind` `/topics` `/overview` `/backup` `/health` `/kb <words>`

## Required variables
`BOT_TOKEN` (from @BotFather) and `OWNER_ID` (your numeric Telegram id). Everything else is optional.

## Honest limits
- Telegram, Groq, Gemini, YouTube, Facebook and TikTok live calls were tested with mocks only. Test with sample content first.
- TikTok defaults to drafts: public auto-post needs a TikTok audit. YouTube uploads may stay private until Google audits your API project.
- AI answers are suggestions labelled with the provider; free-tier limits and model names change.
- Railway Free is not a dependable 24/7 host.
- Run `python bot.py --export` to turn the single file back into an editable project folder.
- 
