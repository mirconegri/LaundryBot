# Contributing to LaundryBot

Contributions are welcome — especially access control (a `WHITELIST` of allowed `chat_id` values is the known missing piece) and booking-flow improvements.

## Development setup

- Python 3.10 or later.
- Copy `config.example.py` to `config.py` and add a bot token from [@BotFather](https://t.me/BotFather) (use a separate test bot, not the production one).
- Install dependencies with `pip install -r requirements.txt`, then run `python app.py` (long polling, no open ports).

## How to contribute

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/your-feature`).
3. Commit your changes with a clear message in English.
4. Open a Pull Request describing what changed and how it was tested.

For bugs or feature ideas, open an [Issue](https://github.com/mirconegri/LaundryBot/issues).

## Guidelines

- Never commit `config.py` or a real bot token — it is gitignored for a reason. Only `config.example.py` (placeholders only) belongs in the repository.
- Keep the bot runnable via long polling with no infrastructure: no open ports, no server, no database. Any change that adds a server or a database dependency needs to be discussed in an issue first.
- Booking state lives in `data/bookings.json` (runtime data, gitignored — never commit it); keep it human-readable JSON, make sure expired entries are still discarded on load, release timers are re-armed after a restart, and a stale timer cannot cancel a newer booking of the same machine.
- Test the guided conversation end to end in Telegram (`/start`, `/view`, `/free`, `/cancel`) before opening a PR, including a restart with an active booking (it must still be released when its time is up). The bot's user-facing messages are in Italian; keep new ones in Italian too.
