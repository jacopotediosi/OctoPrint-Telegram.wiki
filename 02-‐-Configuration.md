Plugin settings can be accessed via **OctoPrint settings**, by clicking on **"Telegram"** in the sidebar. Please note that only **admin users** are allowed to modify certain sensitive settings.

The plugin settings are organized into tabs. Each of the following sections in this wiki corresponds to one of those tabs.

# Connection

<img width="700" alt="Connection Tab" src="https://github.com/user-attachments/assets/c77c37b5-337d-4d4f-8a7b-a91bf1e857fc" />

This tab allows you to set or change the **Telegram bot token** used by the plugin. Instructions on how to obtain a bot token can be found in the [Installation](https://github.com/jacopotediosi/OctoPrint-Telegram/wiki/01-%E2%80%90-Installation#creating-a-telegram-bot) section of this wiki.

Paste your token into the **Telegram bot token** field (see point `3` in the screenshot above) and test it using the **Test above token** button (point `4` in the screenshot above).

The configuration will only be applied once you click the **Save** button.

# General settings

| | |
|--------------|--------------|
| <img alt="General settings 1" src="https://github.com/user-attachments/assets/4b6d6b82-2019-4791-99e1-7fa65f42e7d0" /> | <img alt="General settings 2" src="https://github.com/user-attachments/assets/06ae2355-b2b3-464b-b015-653b70f57737" /> |

The following points are numbered according to the labels in the screenshots:

2. **Send notification every**: a status message will be sent whenever either the current Z value increases by the specified amount, or the given time has passed since the last notification.  
   * Setting the height to `1.0mm` sends messages at z = 1.0, 2.0, 3.0 and so on.
   * Setting the height to `1.0mm` with a layer height of 0.3 would send messages at z = 1.2, 2.4, 3.6 and so on.
   * Setting the height or time to `0` disables that individual check. Setting **both** to `0` completely disables Z-change notifications during printing.

3. **Delay for finished print notification**: sets a delay before sending the end-of-print message, allowing the print head to move out of the camera view.

4. **Enable emojis**: when disabled, messages sent by the bot will not include emojis.

5. **Message on a loop**: when enabled, the plugin will continuously poll the printer to retrieve print status, even for jobs started from the SD card. Enable this if you primarily print from SD, but be aware that functionality may be limited and some features might not work correctly.

6. **Gifs generation prerequisites**: these status badges indicate whether the required software for GIF creation is installed. If they appear red, the dependencies are missing. Follow the instructions in the [Additional Requirements](https://github.com/jacopotediosi/OctoPrint-Telegram/wiki/01-%E2%80%90-Installation#additional-requirements) section to install them.

7. **Enable GIFs**: check this box to enable GIF generation. GIFs are only generated for notification events where they are explicitly enabled in the [Notification messages](#notification-messages) tab — this setting acts as a global switch. Enable it only if your OctoPrint server is sufficiently powerful (e.g., a Raspberry Pi 4B+ is suitable), as GIF generation may impact performance on lower-end systems.

8. **Pre / Post image actions**: here you can define actions (G-code or system commands) to be executed **before and after** capturing webcam snapshots. This is useful, for example, to run a script that turns on LEDs before taking a picture.

# Chats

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

# Notification messages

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