Plugin settings can be accessed via **OctoPrint settings**, by clicking on **"Telegram"** in the sidebar. Please note that only **admin users** are allowed to modify certain sensitive settings.

The plugin settings are organized into tabs. Each of the following sections in this wiki corresponds to one of those tabs.

# Connection

<img width="700" alt="Connection Tab" src="https://github.com/user-attachments/assets/c77c37b5-337d-4d4f-8a7b-a91bf1e857fc" />

This tab allows you to set or change the **Telegram bot token** used by the plugin. Instructions on how to obtain a bot token can be found in the [Installation](https://github.com/jacopotediosi/OctoPrint-Telegram/wiki/01-%E2%80%90-Installation#creating-a-telegram-bot) section of this wiki.

Paste your token into the **Telegram bot token** field (see point `3` in the screenshot above) and test it using the **Test above token** button (point `4` in the screenshot above).

The configuration will only be applied once you click the **Save** button.


# General

**The paragraph numbers below correspond to the numbers in the picture!**

1. Token: Enter your bot token here. You got this from @botfather, when you [created](#create-telegram-bot) your bot there. *(admin users only)*

2. After hitting 'Test this token', the current connection status will be shown and the bot is connected on success. *(admin users only)*

3. Send notification every: Whenever the current z value grows by this value (or more) or the given time has passed since the last notification, a message will be sent.
   * Setting the height to 1.0mm would send messages at z=1.0, z=2.0, z=3.0 and so on.
   * Having the height at 1.0mm with a layer height of 0.3 would send messages at z=1.2, z=2.4, z=3.6 and so on.
   * Setting the time or height to `0` disables those checks. Setting both values to `0` completely disables automatic notifications while printing.

4. Set a delay to wait for print head moving out of camera view on end of print.

5. Choose if you want to send an image along with the "Not connected to a printer" message. (green = send image, yellow=no image)

6. If send emojis is enabled, emojis will be send within messages. If disabled, all emojis in messages will be changed to empty strings.

	<img src="https://raw.githubusercontent.com/jacopotediosi/OctoPrint-Telegram/screenshots/set_general.png" alt="General settings" width="70%" align="center"/><br><br><br>

# Users

There are users (private chat with single user) or groups you will see in the list of known chats. These settings are only accessible by admin users.

**The paragraph numbers below correspond to the numbers in the picture!**

1. When clicking the *command* icon, a dialog with a list of checkboxes for every accepted command will open. Check a box to enable the user/group to use the command. When done, close the dialog. Don't forget to enable general command execution in `3.`

2. By clicking on the *notification* icon, a dialog with a list of checkboxes for every known notification event will open. Checked notifications will be send to the user/group. When done, close the dialog. Don't forget to activate general notification in `3.`

3. **IMPORTANT**<br>**a)** By clicking the *pencil* icon, you are able to enable/disable commands and notifications for the user/group in general. This will not affect the settings you made in `1.` and `2.`. It's an easy way to quickly activate/deactivate a user/group without changing the settings. You will find the following options:
	* For users:
	  * *Allow to send commands*: This option will give the user the ability to send commands you defined in `1.`
	* For groups:
	  * *Allow user commands*: This will allow *known* users to send commands. Settings of the specific users will be used. No other users in the group are allowed to send commands.
		```
		Example: User A, B and C are in one group. Only user A and B are known by the bot.
		User A has /print enabled and user B has not. Both have /status enabled.
		So user A is allowed to send /print and /status while user B is only allowed to
		send /status. User C is not allowed to send any command.
		```

	  * *Allow to send commands*: When this option is enabled, all users in the group are allowed to send commands. Choose the allowed commands by setting up `1.` for the group. If *Allow user commands* is enabled, known users will have the ability to send commands activated for them but not for the group.
		```
		Example: 'Allow user commands' is enabled for the group. User A and B are in the group.
		Only user A is known by the bot. User A has /print enabled and the group has not.
		The group has /status enabled but user A not. So user A is allowed to send
		/print (user rights) and /status (group rights) while user B is only allowed to send
		/status. If 'Allow user commands' is disabled, also A will only be able to send /status.
		```
	* For both:
	  * *Send notifications*: This will allow the bot to send the notifications you enabled in `2.` to the user/group.

	**b)** Click the *trash bin*, to delete the user. The user is only deleted if you hit 'Save' on settings dialog.

	<img src="https://raw.githubusercontent.com/jacopotediosi/OctoPrint-Telegram/screenshots/set_user.png" alt="User settings" width="70%" align="center"/><br><br><br>

# Notifications

In this section you can configure the content of the notification messages.

**The paragraph numbers below correspond to the numbers in the picture!**

1. These three buttons will open dialogs which provide you information about using markup, variables and emojis in the messages.

2. Enter the text you want to send when the specific event happens.

3. Choose if you want to send an image along with the notification message. (green = send image, yellow=no image)

4. ~~With this option you select if the image and the text are send in one message or in two separated messages. Only available if you choose to send an image.~~ **NOT AVAILABLE ANYMORE**

5. This buttons sets the markup options for the message text. Only available when no image will be send or if image will be send in a separate message.

6. You can use variables in the messages :
   * `{file}`, `{path}` (only usable while printing) - The currently printing file, with or without path information.
   * `{z}` (only for height change events) - The current z value.
   * `{percent}` (only useful for height change notifications) - The current percentage of the print progress.
   * `{time_done}`, `{time_left}`, `{time_finish}` (only useful for height change events) - Time done / left in the print and ETA.
   * `{bed_temp}`, `{e1_temp}`, `{e2_temp}` - Temperatures of bed, extruder 1 and extruder 2.
   * `{bed_target}`, `{e1_target}`, `{e2_target}` - Target temperatures of bed, extruder 1 and extruder 2.
   * `{currentLayer}`, `{totalLayer}` - the current and total layers number (need the plugin [DisplayLayerProgress](https://github.com/OllisGit/OctoPrint-DisplayLayerProgress))
   * You are also able to access the current printer state data. See [here](./dev_utils/datastructures/octoprint/_printer.get_current_data.py) for datastructure of this data. The base variable is `{status}`.
	```
	Example: {status[progress][filepos]} - will insert the actual position in the printed file.
	```

	<img src="https://raw.githubusercontent.com/jacopotediosi/OctoPrint-Telegram/screenshots/set_messages.png" alt="Optional bot settings" width="70%" align="center"/>