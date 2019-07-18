Welcome to the wiki of the Telegram Plugin for Octoprint!

### Links

* [Development guide](development-guide)
* [Add commands and notifications](add-commands-and-notifications)

### F.A.Q.

#### How do I enable debug logging?

In the _Settings_ panel select the _Logging_ entry and add the Telegram Plugin entries setting all of them to the `DEBUG` level:

* `octoprint.plugins.telegram`
* `octoprint.plugins.telegram.TCMD`
* `octoprint.plugins.telegram.TMSG`

Additionally, in the _Telegram Plugin_ entry, enable the `DEBUG` logging level