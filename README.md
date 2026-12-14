# 🦜 Parrot

A Discord bot that repeats messages, looks after a shared server pet, sends anime reaction GIFs and runs mini games.

## Commands

| Command | What it does |
|---|---|
| `/repeat_start channel message seconds` | Repeats a message on a timer (Manage Server) |
| `/repeat_stop channel` | Stops it (Manage Server) |
| `/repeat_list` | Lists active repeats (Manage Server) |
| `/pet` | Checks on the server pet |
| `/feed`, `/play` | Looks after the pet (every 5 minutes per person) |
| `/pet_name name` | Renames the pet (Manage Server) |
| `/pat`, `/kiss`, `/smile` | Anime GIF reactions from [nekos.best](https://nekos.best) |
| `/trivia` | Trivia with buttons |
| `/rps move` | Rock paper scissors |
| `/eightball question` | Magic 8-ball |
| `/roll sides` | Rolls a die |
| `/setup` | sets up channels in a server | (still in beta)

## Setup

You need [Python](https://www.python.org/downloads/) and a bot application from the [Discord Developer Portal](https://discord.com/developers/applications).

1. Invite the bot with the `bot` and `applications.commands` scopes and the **View Channels** and **Send Messages** permissions.
2. Create a file named `.env` in the bot's folder:
   ```
   DISCORD_TOKEN=your-token-here
   ```
3. Install and run (on Mac or Linux, use `python3` instead of `py`):
   ```
   py -m pip install -r requirements.txt
   py bot.py
   ```

## Keep your token secret

Never upload or share `.env`. If your token leaks, reset it in the Developer Portal right away.

## Rules

Only use the repeater where the server's owners allow it. No spam or raids.
Do not use this bot for raids or spam. You are responsible for how you use it, and the creator is not liable for misuse.
