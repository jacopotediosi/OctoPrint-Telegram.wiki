# Logs location

Starting from [version 1.7.0](https://github.com/jacopotediosi/OctoPrint-Telegram/releases/tag/1.7.0) of OctoPrint-Telegram, the logs are stored in a separate file from `octoprint.log`.

You can find them under *OctoPrint Settings → Logging → plugin_telegram.log*. **This is the file you need to attach to issues to report bugs.**

![Logs location](https://github.com/user-attachments/assets/c1afb356-5263-42b6-b221-a78c0d33784e)

# Logging levels

If possible, to ensure the logs are as detailed as possible, please **enable the DEBUG level for the `octoprint.plugins.telegram` logger** under *OctoPrint Settings → Logging → Logging Levels*, then reproduce the issue again after saving the settings.

The video below shows the procedure:

![Set Logging Level to DEBUG](https://github.com/user-attachments/assets/fa2a2816-672f-4b75-89e3-60845e6f313d)

Remember to remove the custom logging level setting after attaching the logs to the issue.

The logs should never include your Telegram bot token, as a dedicated filter redacts it automatically. However, it's still recommended to double-check the logs for sensitive data before uploading them.
