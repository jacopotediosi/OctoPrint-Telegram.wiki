# Available commands

Below are the commands that can be sent to the bot via Telegram:

- **`/abort`** - Abort current print (confirmation required).

- **`/con`** – Connect/disconnect the printer. Through a button menu, you can choose between auto connect, using defaults to connect, or manual connect (selecting port/baudrate/printer profile). You can also change the connection defaults and enable/disable auto connect.

- **`/ctrl`** – Trigger the controls defined in OctoPrint. Only plain controls (without input or output) will be available. If a confirmation is defined for the control, it will be shown before execution. See the [OctoPrint documentation](http://docs.octoprint.org/en/master/configuration/config_yaml.html#controls) for details on configuring controls. It is recommended to install the [Custom Control Editor](http://plugins.octoprint.org/plugins/customControl/) plugin to support this functionality.

- **`/dontshutup`** – The opposite of the `/shutup` command. Resumes notification messages from the bot after it had been muted.

- **`/filament`** – Displays your filament spools along with their usage percentage. You can also change the active filament spool using this command. Requires the [Filament Manager Plugin](https://plugins.octoprint.org/plugins/filamentmanager/).

- **`/files`** – Lists the files available for printing and allows file management (upload, copy, download, view details, etc.) through a button menu.

- **`/gcode`** – Sends G-code to the printer. The G-code command must be separated from `/gcode` by an underscore, e.g. `/gcode_M117 HelloWorld`.

- **`/gif`** – Record a 5-second GIF for each configured webcam. Please check [the requirements](https://github.com/jacopotediosi/OctoPrint-Telegram/wiki/01-%E2%80%90-Installation#gifs-generation) to enable gifs generation.

- **`/help`** - Show available commands.

- **`/home`** - Home the printer's print head.

- **`/on`** – Turns on the printer power via the [PSU Control plugin](https://plugins.octoprint.org/plugins/psucontrol/) or the [OctoPrint-TuyaSmartplug plugin](https://plugins.octoprint.org/plugins/tuyasmartplug/).

- **`/off`** – Turns off the printer power via the [PSU Control plugin](https://plugins.octoprint.org/plugins/psucontrol/) or the [OctoPrint-TuyaSmartplug plugin](https://plugins.octoprint.org/plugins/tuyasmartplug/).

- **`/photo`** – Captures a photo from each configured webcam.

- **`/print`** – Starts a print, allowing you to choose between the loaded file (e.g. the previous print) or browsing the complete list of available files.

- **`/settings`** - Displays the current notification settings and allows you to change them.

- **`/shutup`** - Disables automatic notifications until the print finishes.

- **`/status`** – Receive a status message (printing, not printing, paused, etc.) with details about the current print and snapshots/videos from the webcams (if configured).

- **`/supergif`** – Record a 10-second GIF for each configured webcam. Please check [the requirements](https://github.com/jacopotediosi/OctoPrint-Telegram/wiki/01-%E2%80%90-Installation#gifs-generation) to enable gifs generation.

- **`/sys`** - Execute OctoPrint system commands defined in *config.yaml*. If a confirmation is set for a system command, it will be requested before execution. See [OctoPrint documentation](http://docs.octoprint.org/en/master/configuration/config_yaml.html#system) for details on configuring system commands. Installation of the [System Command Editor plugin](http://plugins.octoprint.org/plugins/systemcommandeditor/) is recommended.

- **`/togglepause`** - Pause or resume the current print.

- **`/tune`** - Adjust feed rate, flow, and temperatures.

- **`/upload`** - You can simply send a G-code file or a ZIP file to the bot to save it in OctoPrint’s upload folder. If you send this command, the bot will tell you the same. In groups, make sure to attach the file as a reply to the bot message if [privacy mode](https://core.telegram.org/bots/features#privacy-mode) is enabled.

- **`/user`** - Retrieves user or group information. This includes saved user/group data, allowed commands, and notifications enabled for the chat.

# Notification messages

Below are the events for which you can receive notification messages:

- **`Alert`** – Triggered when OctoPrint sends the M300 G-code to sound the printer buzzer.

- **`Connected`** – Triggered when OctoPrint connects to the printer.

- **`Disconnected`** – Triggered when the printer disconnects from OctoPrint.

- **`Error`** – Triggered in case of an unrecoverable error (e.g., thermal runaway or connection loss).

- **`gCode_M600`** – Triggered when OctoPrint sends the M600 G-code (filament change) to the printer – only for prints started via OctoPrint.

- **`Home`** – Triggered when OctoPrint sends the home command (G-code G28) to the printer.

- **`MovieDone`** – Triggered when the timelapse movie is completed.

- **`plugin_octolapse_movie_done`** – Triggered when the Octolapse plugin finishes rendering the movie.


- **`plugin_pause_for_user_event_notify`** – Triggered when the printer requests user interaction, via 'echo:busy: paused for user' or '//action:paused' on the serial line.

- **`PrintDone`** – Triggered when a print completes successfully.

- **`PrinterShutdown`** – Triggered when OctoPrint shuts down.

- **`PrinterStart`** – Triggered when OctoPrint starts.

- **`PrintFailed`** – Triggered when a print fails.

- **`PrintPaused`** – Triggered when a print is paused.

- **`PrintResumed`** – Triggered when a print is resumed.

- **`PrintStarted`** – Triggered when a print starts.

- **`StatusNotPrinting`** – Triggered on user request when no print is running.

- **`StatusPrinting`** – Triggered on user request when a print is running.

- **`UserNotif`** – Triggered when the printer sends 'echo:UserNotif TEXT' over serial, e.g. from a G-code like 'M118 E1 UserNotif TEXT'.

- **`ZChange`** – Triggered when the printer's Z-height changes (new layer).