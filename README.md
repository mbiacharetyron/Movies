# tg_resend

Resend Telegram media from a bot chat (or any chat) **without the bot's inline buttons** and without the "Forwarded from" header.

Media is reused by reference (Telegram's stored file id), so nothing is downloaded or re-uploaded — even a 1.5 GB file is sent instantly. The new message is posted from **your own account** using [Telethon](https://github.com/LonamiWebs/Telethon).

## Features

- Resend by message id, last N media messages, or text search
- Keep, replace, or strip the original caption
- Post into forum groups with Topics (`--topic`)
- List your chats, a chat's recent messages, or a group's topics to find ids
- Interactive `--fetch` mode: search several bots at once, sort the results, pick files, and choose a destination and topic
- Handles Telegram flood-wait limits automatically

## Requirements

- Python 3.8+
- `telethon`
- A Telegram API ID and hash from <https://my.telegram.org> → **API development tools**

```bash
pip install telethon
```

## Configuration

Create a `.env` file next to `tg_resend.py` (it is git-ignored). Values already set in the environment take precedence.

```env
TG_API_ID=1234567
TG_API_HASH=abcdef0123456789abcdef0123456789

# Bots searched by --fetch (with or without the leading @)
USERNAME_BOT_1=@SomeMovieBot
USERNAME_BOT_2=AnotherMovieBot
```

You can also set the variables directly:

```bash
export TG_API_ID=1234567
export TG_API_HASH=abcdef0123456789...
```

On the first run Telethon asks for your phone number and login code, then saves the session to `tg_resend.session` (also git-ignored). **Keep session files private** — they hold your account's auth key.

## Usage

```bash
python tg_resend.py [--source CHAT] [--target CHAT] <mode> [options]
```

`CHAT` can be an `@username`, `me` (Saved Messages), or a numeric chat id such as `-1001234567890`.

### Modes (choose one)

| Flag | Description |
| --- | --- |
| `--ids ID [ID ...]` | Resend specific message ids |
| `--last N` | Resend the last N media messages |
| `--search TEXT` | Resend media messages matching TEXT |
| `--list N` | List the last N messages of `--source` with their ids |
| `--dialogs [FILTER]` | List your chats with `@username` and id (optional name filter) |
| `--topics` | List the topics of the `--target` forum group |
| `--fetch [TITLE]` | Interactive search across all `USERNAME_BOT_*` bots |

### Options

| Flag | Default | Description |
| --- | --- | --- |
| `--topic ID` | none | Topic id to post into (`1` = General) |
| `--keep-caption` | off | Copy the original caption and its formatting |
| `--caption TEXT` | none | Use this caption instead |
| `--limit N` | `200` | How far back `--last`, `--search` and `--fetch` look |
| `--sort MODE` | prompt | `--fetch` result order: `relevance`, `alpha`, `date-asc`, `date-desc` |
| `--session NAME` | `tg_resend` | Session file name |

### Examples

```bash
# Find a chat's id or username
python tg_resend.py --dialogs movie

# List recent messages in a bot chat to get their ids
python tg_resend.py --source @SomeMovieBot --list 15

# Send the last 3 media messages to Saved Messages
python tg_resend.py --source @SomeMovieBot --target me --last 3

# Send by filename or caption text
python tg_resend.py --source @SomeMovieBot --target @friend --search "Unexpected Christmas"

# Send specific ids and keep the original caption
python tg_resend.py --source @SomeMovieBot --target -1001234567890 --ids 812 815 --keep-caption

# List a forum group's topics, then post into one
python tg_resend.py --target -1001234567890 --topics
python tg_resend.py --source @SomeMovieBot --target -1001234567890 --topic 42 --last 1

# Interactive search across all configured bots
python tg_resend.py --fetch "Money Heist"
python tg_resend.py --fetch --sort date-desc
```

## Interactive `--fetch` mode

1. Searches every `USERNAME_BOT_*` chat from `.env` for the title (prompts for one if omitted).
2. Asks for a sort order when there are several hits (unless `--sort` is given).
3. Lets you pick one or more results: `2`, `1-3`, `1,3,5-7`, or `all`.
4. Asks where to send them:
   - `1` — Saved Messages
   - `2` — the **PIRATE MOVIES PRO** group (found among your dialogs by name), then asks which topic

Type `c`, `cancel`, `q` or `quit` at any prompt to stop.

> The second destination is hard-coded in `interactive_fetch()` in [tg_resend.py](tg_resend.py). Change the name passed to `find_dialog()` there to use a different group.

## Notes

- Messages are sent one at a time with a 1-second pause; flood waits are handled by sleeping for the time Telegram requests.
- Only messages that contain media are resent; text-only messages are skipped.
- Respect copyright and the terms of the bots and chats you use.
