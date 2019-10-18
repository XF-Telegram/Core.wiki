Welcome to the installation guide! Here we explain, how add-on should be installed and tuned.

# Creating a bot
Add-On requires a previously created Telegram bot for performing authentication and any another integration actions.
1. In Telegram, find [@BotFather](https://t.me/BotFather) account. This is a bot for users who can help you create your own bot account.
2. Execute `/newbot` command.
3. Fill bot name (you can change him in any time later) in message text. For example, `SourceModders Community`.
4. Fill bot username. It must ends in `bot`. For example, `sourcemodders_bot` or `sourcemoddersBot`.
5. You receive from BotFather token to access the HTTP API. Copy and save it. He will need when we will install addon.
6. Execute `/setdomain` command.
7. Select bot.
8. Send your domain where you setup addon. For example, `forum.sourcemodders.com`.
9. _(optional)_ Execute `/setuserpic`, select bot and send avatar for bot.

# Add-On installation 
1. Download release archive build.
2. Install add-on from ACP or cli (`php cmd.php xf-addon:install SModders/TelegramCore`)
3. _(optional)_ If you have issues with accessing to Telegram Bot API from web server, you need setup proxy. You can do this in ACP, **Options** -> **Telegram** -> **Proxy connection string** (`/admin.php?options/groups/smodders_telegram/#smodders_tgcore__proxy`).
4. Go to `Connected accounts` in ACP, find Telegram and select.
5. In `Token` field paste your token to access the HTTP API and save.
6. If add-on can connect to Telegram API, options will be saved successfully.
7. Use `Test provider` feature in ACP for testing provider.
8. _(optional)_ Go to **Options** -> **Telegram** and set up `Update Mode`.