# 🧺 LaundryBot

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

LaundryBot is a Telegram bot that lets students in a dormitory **book and manage laundry machines** through a guided conversation, replacing manual paper/message-based booking with an automated, persistent system.

## Table of Contents

- [Preview](#preview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Configuration and Environment](#configuration-and-environment)
- [Contributing](#contributing)
- [License](#license)

## Preview

**Before and After**

<table align="center">
  <tr>
    <td align="center">
      <b>Before LaundryBot</b><br>
      <i>All bookings were done manually using messages and notes</i>
    </td>
    <td align="center">
      <b>After LaundryBot</b><br>
      <i>Users book washing machines and dryers directly via Telegram</i>
    </td>
  </tr>
  <tr>
    <td align="center"><img src="images/before.png" width="300"></td>
    <td align="center"><img src="images/after.png" width="300"></td>
  </tr>
</table>

## Features

- Guided, conversational booking flow: choose machine type (washer/dryer) → choose a specific available machine → set duration in minutes
- Tracks 5 washing machines (`A`–`E`) and 4 dryers (`1`–`4`), only offering machines that aren't currently booked
- `/view` command shows all active bookings with live remaining time
- `/free` command to manually release a machine before its timer expires
- Automatic release: each booking schedules its own background task that frees the machine when time is up
- Bookings persist to a local JSON file (`data/bookings.json`) and survive bot restarts — expired bookings are discarded on load
- Runs via long polling — no server, open ports, or webhook hosting required for local testing

## Tech Stack

- **Language:** Python 3.10+
- **Framework:** [`python-telegram-bot`](https://github.com/python-telegram-bot/python-telegram-bot) `>=22.0` (async, PTB v20+ `ConversationHandler`-based API)
- **Storage:** local JSON file (no database)
- **Optional:** `Flask` is listed in `requirements.txt` for potential webhook/web-dashboard integration, but the current implementation runs exclusively via long polling and does not instantiate a Flask app

> `config.example.py` also defines an `ADMIN_CHAT_ID` placeholder for future admin features; it is not currently read anywhere in `app.py`. Likewise, `data/users.json` exists in the repository but isn't referenced by the current codebase — both may be reserved for planned functionality.

## Project Structure

```
LaundryBot/
├── app.py              # Main bot logic (conversation handlers, booking/release logic)
├── config.py            # Your bot token (not committed)
├── config.example.py   # Template for config.py
├── requirements.txt    # Python dependencies
├── data/
│   ├── bookings.json   # Active bookings (auto-generated, not committed)
│   └── users.json      # Present in repo but not currently used by app.py
└── images/
    ├── before.png
    └── after.png
```

## Getting Started

### Prerequisites

- Python 3.x (a recent 3.9+ version is recommended for compatibility with PTB's async API)
- A Telegram account and a bot token from [@BotFather](https://t.me/BotFather)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/mirconegri/LaundryBot.git
cd LaundryBot
```

**2. Create and activate a virtual environment**

```bash
python -m venv venv
```

- **Windows:** `venv\Scripts\activate`
- **macOS / Linux:** `source venv/bin/activate`

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Create your bot on Telegram**

1. Open Telegram and search for `@BotFather`
2. Send `/newbot` and follow the instructions
3. Copy the token you receive (e.g. `7312456789:AAF...`)

**5. Configure the bot**

```bash
cp config.example.py config.py      # macOS / Linux
copy config.example.py config.py    # Windows
```

Open `config.py` and paste your token:

```python
BOT_TOKEN = "your_token_here"
```

**6. Run the bot**

```bash
python app.py
```

You should see `🤖 LaundryBot is running...` in the terminal. Open Telegram, search for your bot, and start with `/start`.

## Usage

| Command | Description |
|---------|-------------|
| `/start` | Start a new booking (guided conversation) |
| `/view` | Show all active bookings with remaining time |
| `/free` | Manually free a machine before the timer expires |
| `/cancel` | Cancel the current operation (during a conversation) |
| `/help` | Show the list of available commands |

**Example booking flow:**

```
/start
> 🫧 Lavatrice   🌀 Asciugatrice
[user selects Lavatrice]
> Quale lavatrice vuoi prenotare?  A  B  C  D  E
[user selects A]
> ⏱ Per quanti minuti la userai?
[user enters 40]
✅ A prenotata da [user] per 40 minuti.
```

## Configuration and Environment

Configuration is provided via a local `config.py` file (not committed — copy it from `config.example.py`):

| Variable | Description | Required |
|---|---|---|
| `BOT_TOKEN` | Telegram bot token obtained from `@BotFather` | Yes |
| `ADMIN_CHAT_ID` | Telegram user ID (from `@userinfobot`), intended for future admin features | No — present in the template but not currently used by any command |

No `.env` file is used; `config.py` is excluded from version control via `.gitignore`.

## Contributing

Contributions are welcome! To propose a change:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes with a clear message
4. Open a Pull Request

Found a bug or have a feature idea? Open an [Issue](https://github.com/mirconegri/LaundryBot/issues).

### 👤 Author & Connect

**Mirco Negri** — *Computer Science Student @ UniTrento*

[![Portfolio](https://img.shields.io/badge/Portfolio-00599C?style=for-the-badge&logo=globe&logoColor=white)](https://mirconegri.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/mirconegri)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mirco-negri-263810225)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mirconegri06@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/mirco_negri_?igsh=MWtlbXY0a3R4NTJmNA==)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/share/172rhaPCUK/)

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
<br>
© 2026 Mirco Negri
