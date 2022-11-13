Keep in mind that [Swift Dialog](https://github.com/bartreardon/swiftDialog) uses MarkDown to display text formatting. You should be able to pass this markdown directly from your configuration file as shown in the examples below.
## Title \<string\>
The Title of the Notification and Swift Dialog messages. See <--title> option of [Swift Dialog](https://github.com/)

Default value: "Please Restart"
## AggroMessage \<string\>

Default value: "\*\*Please save your work and restart\*\*"
## NormalMessage \<string\>

Default value: "In order to keep your system healthy and secure it needs to be restarted.  \\n\*\*Please save your work\*\* and restart as soon as possible."
## NotificationMessage \<string\>

Default value: "In order to keep your system healthy and secure it needs to be restarted.  \nPlease save your work and restart as soon as possible."
## NotificationIcon \<string\>
Path to an icon you would like included in the Notification Center message.
Please note: Due to limitations on how macOS works, the prominent icon of a Notification Center message will always be the Dialog.app icon. See [Swift Dialog](https://github.com/bartreardon/swiftDialog) documentation for more details.

Default value: ""
## MessageIcon \<string\>
Path to the icon which will be used for Renew Swift Dialog windows. This can be a locally stored file, an SF Symbol, an App Bundle, or a hosted file. See [Swift Dialog](https://github.com/) documentation for details.

Default value: "SF=bolt.circle color1=pink color2=blue"
## AdditionalDialogOptions  \<string\>
Any additional Swift Dialog options you wish to include can be provided here. This was tested primarily with --titlefont and --messagefont options, but other compatible Swift Dialog options will likely work. See [Swift Dialog](https://github.com/bartreardon/swiftDialog) documentation for options and formatting.

Default value: ""
## SecretQuitKey  \<string\>
By default, Swift Dialog can be quit using the CMD+Q option. This is undesirable for our purposes, and so a "secret quit key" is set by default and can be changed in the configuration file. 
This must be a single character, and cannot be a capital letter or symbol requiring the shift key.

**To quit a Renew message without being required to restart, use CMD+] or CMD + your Secret Quit Key.**

Default value: "]"