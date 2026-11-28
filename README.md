<div align="center">

# KawaiiEditor

**A tiny Telegram bot that instantly rewrites every message you send into kawaii-style text.**

[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org)
[![Telegram](https://img.shields.io/badge/Telegram-26A5E4?logo=telegram&logoColor=white)](https://core.telegram.org/bots/features#business-mode)
[![License: MIT](https://img.shields.io/badge/License%3A%20MIT-green)](./LICENSE)

[Installation](#-installation) · [Configuration](#️-configuration) · [Usage](#-usage) · [How it works](#-how-it-works)

</div>

---

## About

KawaiiEditor is a Telegram bot built on the [Business connection API](https://core.telegram.org/bots/features#business-mode). Link it to your Telegram account, and every text message **you** send will be automatically edited in place into a sparkly "kawaii" version — uppercase leet-speak, cute inserts, kaomoji and decorative wrappers. Messages from other people in your chats are left untouched.

## 📦 Installation

Requires Python 3 with pip.

```bash
git clone https://github.com/subarash-ii/KawaiiEditor.git
cd KawaiiEditor
pip install -r requirements.txt
```

## ⚙️ Configuration

The bot reads its token from a `.env` file in the project root. Get a token from [@BotFather](https://t.me/BotFather), then create the file:

```env
BOT_TOKEN=your_bot_token_here
```

| Variable | Description |
|---|---|
| `BOT_TOKEN` | Bot token from [@BotFather](https://t.me/BotFather). Required — the bot won't start without it. |

## 🚀 Usage

```bash
python main.py
```

The bot runs with long polling, so no webhook setup is needed — it works anywhere Python runs.

> [!NOTE]
> The bot works through [Telegram Business](https://telegram.org), which requires a Telegram Premium subscription. Connect the bot to your account under **Settings → Telegram Business → Chatbots**, then just send messages as usual and watch them get restyled.

## 🌸 How it works

`process_text.py` applies the following transformations to your message:

- Uppercases the text and swaps Cyrillic letters for digits: `И→1`, `Е/Ё→3`, `А→4`, `Т→7`, `О→0`
- With ~35% chance appends a cute insert like `*кусь*` or `*ня~`
- Replaces punctuation with decorative variants: `。`, `¡¡`, `¿¿`, `⹁`, `—`
- Appends a random kaomoji (`:3`, `(⁠≧⁠▽⁠≦⁠)`, `o(>ω<)o`, ...) and a random emoji (🌸 🎀 🍪 ...)
- Wraps everything in random decorations, e.g.: `꒰ 🍓 — «ПР1В3Т¡~ :3» ꒱`

Each message gets a random combination, so no two look alike.

## License

Distributed under the [MIT](./LICENSE) license.
