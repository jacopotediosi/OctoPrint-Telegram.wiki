# Installation

To set up Octoprint Telegram, you have to follow the following three steps.

## Create Telegram Bot

To allow the plugin to send messages via telegram, you need to register a telegram bot.

If you already have a bot, you only need your bot token to proceed. GOTO `4.` (optional) or go directly over to [Plugin Setup](#plugin-setup).

1. Contact [@botfather](http://telegram.me/botfather) in Telegram Messenger. Either click the link or use the "new chat" / "search" feature of your telegram client to search for "@botfather".


2. Send `/newbot` to @botfather. Enter a name for the bot, e.g. "JoeDoe Octoprinter Bot". Then enter a username for the bot, e.g. "JoeDoeOctoprinterBot". This username has to end in "bot".


3. The botfather hands you a token. You need this to use your bot. Keep this token secret!

	<img src="https://raw.githubusercontent.com/jacopotediosi/OctoPrint-Telegram/screenshots/bot_new.png" alt="Register new bot" width="35%" align="center"/>


## Plugin setup

1. Install the plugin via the bundled [Plugin Manager](https://github.com/foosel/OctoPrint/wiki/Plugin:-Plugin-Manager) or manually using this URL: `https://github.com/jacopotediosi/OctoPrint-Telegram/archive/master.zip`


2. Now enter Octoprint settings and select *Telegram* on the left.


3. Enter the token you got from botfather into the field "Telegram Token".


4. Hit the "Test this token" button. It should report success.


5. Hit "Save" at the bottom of the settings dialog.

6. If you want to create gif and receive them as notification we use ffmpeg like timelapse (if problem please check timelapse is configured).
you'll have to install CpuLimit to be able to create gif so please for raspberry connect to your raspberry with putty (for example) and execute
sudo apt-get install cpulimit

Congratulations! Your printer is now connected to your Telegram bot.

## User setup

1. Open your Octoprint settings and select *Telegram* on the left.


2. Send a start message (any message will do) to your new bot. You should receive a message from your bot which tells you something like "Now I know you".


3. Now hit the "reload" button under the known chats list. The chat should appear in the list.


4. Save settings to accept new user(s)/group(s) in list.


5. Now reopen octoprit settings and check/set the configurations for new users. (see [below](#users))