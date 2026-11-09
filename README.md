# Instagram, YouTube and Shazam Telegram Bot

A Telegram bot that downloads Instagram and YouTube media and identifies songs from audio. Written in Python with pyTelegramBotAPI, yt-dlp and ShazamIO.

## Features

- **Instagram:** send a link to download the video or extract its audio
- **YouTube:** send a link, or search by text and pick from the results
- **Song recognition:** identify music from voice messages, audio, video and video notes
- **Three languages:** Uzbek, Russian and English, saved per user
- **Fair processing:** each user has a separate FIFO queue, with a limit of 5 requests per minute
- **Optional audio cache:** PostgreSQL stores Telegram file IDs, so repeated requests are not downloaded again

## Tech stack

Python, pyTelegramBotAPI, yt-dlp, ShazamIO, pydub, imageio-ffmpeg, SQLite, PostgreSQL (optional)

## Run locally

```bash
git clone https://github.com/Quvonchbek-man/instagram-youtube-shazam-bot.git
cd instagram-youtube-shazam-bot
pip install -r requirements.txt
```

Create a `.env` file in the project folder:

```
BOT_TOKEN=your_telegram_bot_token

# Optional audio cache
DB_TYPE=postgresql
DB_HOST=localhost
DB_NAME=bot_cache
DB_USER=postgres
DB_PASSWORD=your_password
DB_PORT=5432
```

Then start the bot:

```bash
python bot.py
```

Some Instagram and YouTube content requires a logged-in session. To use one, export cookies from a spare account into a `cookies.txt` file in the project folder. Both `.env` and `cookies.txt` are excluded from Git, so never commit them.

## Bot commands

| Command | Purpose |
|---|---|
| `/start`, `/help` | Show the welcome message |
| `/instagram` | How to download from Instagram |
| `/youtube` | How to download from YouTube |
| `/shazam` | How to recognize a song |
| `/lang` | Change the language |

## Note

This is a personal project. Download only content you have the right to use, and follow the terms of each platform.
