## Requirements and Dependencies
- [SwiftDialog - By Bart Reardon]( https://github.com/bartreardon/swiftDialog)
  - SwiftDialog v2.0 ore newer is required for Notification Center features
- macOS 11+

## Install from PKG
The provided PKG consists of the Renew script and the Global LaunchAgent (and pre/post scripts to manage loading the LaunchAgent.)
_Note that at this time the pkg is not signed, but we're working on this and hope to have it resolved prior to leaving Beta._

## Configuration File
A configuration file containing the RequiredArguments must be installed either manually or via MDM. If the script is called without a valid configuration file present it exits quietly.

## Files and Directories in use
### Default Script Location
`/usr/local/Renew.sh`

### Logging
A basic log can be found inside each user's home folder at `~/Library/Application Support/Renew/Renew.log`

### User Deferral Profile
The file that keeps track of users deferrals is located at `~/Library/Preferences/com.secondsonconsulting.renew.user.plist`

## Install Manually
Renew can be installed manually if you don't like the timing of the provided LaunchAgent. It can be installed into any directory, but since it runs as the logged in user it will need to be executable by all users.