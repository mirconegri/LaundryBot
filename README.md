# LaundryBot

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

> **[Visit the project website](https://laundrybot.mirconegri.com)**

A Telegram bot that lets students in a university dormitory book and manage laundry machines through a guided conversation — replacing a fragmented, message-based manual process with an automated, persistent, self-service system.

## Table of Contents

- [Preview](#preview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Design Decisions](#design-decisions)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration and Environment](#configuration-and-environment)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Preview

<table align="center">
  <tr>
    <td align="center">
      <b>Before LaundryBot</b><br>
      <i>Bookings managed manually via messages and handwritten notes</i>
    </td>
    <td align="center">
      <b>After LaundryBot</b><br>
      <i>Self-service booking directly in Telegram</i>
    </td>
  </tr>
  <tr>
    <td align="center"><img src="images/before.png" width="300"></td>
    <td align="center"><img src="images/after.png" width="300"></td>
  </tr>
</table>

The "After" screenshot shows the earlier English wording; the bot's current messages are in Italian (see [Usage](#usage) for the exact current texts).

## Features

- Guided conversational booking flow: choose machine type (washer/dryer) — select a specific available machine — set duration in minutes
- Manages 5 washing machines (`A`–`E`) and 4 dryers (`1`–`4`), only surfacing machines not currently in use
- `/view` shows all active bookings with the remaining whole minutes, calculated when the command runs (shown as `ancora ~N min`, truncated, not a live countdown)
- `/free` releases a machine manually before its timer expires — any user can free any machine, not only their own booking
- Automatic release: a per-booking background task frees the machine when time is up; after a restart, timers for bookings loaded from disk are re-armed for their remaining time, and a stale timer never cancels a newer booking of the same machine
- Bookings persist to a local JSON file and survive restarts — expired entries are discarded on load and the pruned state is written back
- Duration is any positive whole number of minutes; there is no upper bound
- Runs via long polling — no open ports, no server, no webhook infrastructure required

## Tech Stack

- **Language:** Python 3.10+
- **Framework:** [`python-telegram-bot`](https://github.com/python-telegram-bot/python-telegram-bot) `>=22.0` (async, `ConversationHandler`-based API)
- **Storage:** local JSON file (`data/bookings.json`) — no database dependency

> `requirements.txt` includes `Flask`, intended for a future webhook or web dashboard. The current implementation runs exclusively via long polling and does not instantiate a Flask app.

## Design Decisions

Long polling was chosen over webhooks deliberately: the bot runs on a student laptop, not a server with a public IP or SSL certificate. Long polling requires no infrastructure setup and is functionally equivalent for a low-traffic single-dorm deployment. If the user base grows or the bot is redeployed on a VPS, switching to webhooks would mean adding a webhook endpoint (public URL and TLS) and changing the PTB startup call.

JSON was chosen over SQLite for the same reason — the booking state is small (at most 9 concurrent entries) and human-readable for debugging. A database would add a native dependency with no practical benefit at this scale.

## Project Structure

```
LaundryBot/
├── app.py              # Bot logic — conversation handlers, booking and release
├── config.py           # Bot token (not committed — copied from config.example.py)
├── config.example.py   # Configuration template
├── requirements.txt
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore          # Excludes config.py, data/*.json, venv/
├── data/               # Created at runtime (not in the repo)
│   └── bookings.json   # Active bookings, written by the bot
└── images/
    ├── before.png
    └── after.png
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- A Telegram bot token from [@BotFather](https://t.me/BotFather)

### Installation

```bash
git clone https://github.com/mirconegri/LaundryBot.git
cd LaundryBot
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Copy the configuration template and add your token:

```bash
cp config.example.py config.py   # Windows: copy config.example.py config.py
```

```python
# config.py
BOT_TOKEN = "your_token_here"
```

Run the bot:

```bash
python app.py
```

Open Telegram, search for your bot, and send `/start`.

## Usage

| Command | Description |
|---|---|
| `/start` | Begin a new booking (guided conversation) |
| `/view` | Show all active bookings with remaining whole minutes (calculated on request) |
| `/free` | Release a machine before the timer expires |
| `/cancel` | Abort the current operation (only inside a `/start` or `/free` conversation) |
| `/help` | List available commands |

The bot speaks Italian. Example booking flow, with the bot's exact messages:

```
/start
Bot:  👋 Benvenuto su LaundryBot!
      Cosa vuoi prenotare?
      [🫧 Lavatrice] [🌀 Asciugatrice]
User: 🫧 Lavatrice
Bot:  Quale lavatrice vuoi prenotare?
      [A] [B] [C] [D] [E]        (only machines not currently booked)
User: A
Bot:  ⏱ Per quanti minuti la userai?
User: 40
Bot:  ✅ A prenotata da <username> per 40 minuti.
      Libera alle <HH:MM> circa.
```

`/view` replies with one line per booking, for example `🫧 Lavatrice A — <username> — ancora ~39 min`, or `Nessuna prenotazione attiva. ✅` when nothing is booked.

## Configuration and Environment

| Variable | File | Required | Description |
|---|---|---|---|
| `BOT_TOKEN` | `config.py` | Yes | Telegram bot token from `@BotFather` |
| `ADMIN_CHAT_ID` | `config.py` | No | Reserved for future admin commands — not read by any current handler |

`config.py` and the runtime `data/*.json` files are excluded from version control via `.gitignore`; the `data/` folder is created by the bot on first run. No `.env` file is used.

## Security

- **Token handling:** `BOT_TOKEN` lives in `config.py`, which is listed in `.gitignore` and never committed. The example file (`config.example.py`) contains only a placeholder.
- **Booking state stays on the host:** bookings (machine, Telegram username or first name, end time, minutes) are written to a local JSON file on the machine running the bot, with no external database. Messages themselves go through Telegram, and `/view` shows usernames and remaining time to anyone who uses the bot.
- **No open ports:** long polling means the bot initiates all connections outbound to Telegram's servers. There is no listener, no exposed endpoint, and no SSL certificate required.
- **No authentication layer:** the bot is currently open to anyone who finds it on Telegram. Anyone who finds the bot can book, view and free any machine. For a real deployment, restrict access via a `WHITELIST` of allowed `chat_id` values checked at the start of each handler.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.

Maintained by **Mirco Negri** — Computer Science @ UniTrento.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
