Duo Job Bot

A Telegram bot for quickly finding IT job vacancies on DOU.ua and DOU.eu.
It allows filtering by country, specialization, and work format, and provides instant clickable links.

Author: Oleh Sytnyk

Features

🌍 Filters: country, specialization (QA, Backend, Frontend, DevOps, Design, etc.), and work format (remote, office, contract, part-time).

🔗 Clickable job links for quick access.

💾 Preset saving for faster repeat searches.

🔧 Debug mode (/debug) for checking API requests.

⚡ Quick LinkedIn integration for contacting the author.

Tech Stack

Python 3.10+

Aiogram v3

Aiohttp

Feedparser

BeautifulSoup4

Installation and Setup
1. Clone the repository
git clone https://github.com/<username>/duo-job-bot.git
cd duo-job-bot

2. Create a virtual environment
python -m venv .venv
source .venv/bin/activate   # Linux / macOS
.venv\Scripts\activate      # Windows

3. Install dependencies
pip install -r requirements.txt

4. Configure the bot token

Create a bot using BotFather
 and get your BOT_TOKEN.
Insert the token into main_dou.py:

BOT_TOKEN = "PASTE_YOUR_BOT_TOKEN_HERE"

5. Start the bot
python main_dou.py


Once started, you should see logs like:

Bot started: @YourBotName (id=123456789). Waiting for /start…

Usage

Send /start in the bot chat.

Choose country → specialization → format.

Click 🔎 Search Jobs — the bot will return a list of fresh positions.

For repeated searches, you can:

Edit filters;

Reset your choices;

Save a preset for quick access.

Commands
Command	Description
/start	Start the bot and set up filters.
/reset	Reset current filters.
/about	Information about the author.
/ping	Check if the bot is running.
/debug	Display the latest RSS request URLs.
Contact

LinkedIn – https://www.linkedin.com/in/oleh-sytnyk/
