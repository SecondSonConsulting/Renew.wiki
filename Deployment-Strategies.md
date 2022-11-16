There are many ways to configure Renew to behave right for your environment. This page is meant to show examples of how to use the configuration profiles to change the behavior to suit your needs.

# Configuring RequiredArguments

## Friendly Style
```
<key>RequiredArguments</key>
<dict>
	<key>MaximumDeferrals</key>
	<integer>9999</integer>
	<key>UptimeThreshold</key>
	<integer>14</integer>
	<key>NotificationThreshold</key>
	<integer>9999</integer>
	<key>DeferralDuration</key>
	<integer>23</integer>
</dict>
```

This option set would limit renew to only ever use the macOS Notification Center, and never enter Normal Mode or Aggressive Mode. Users would be notified once their computer has been online for 14+ days, and will only be notified once every 23 calendar hours.

## Neutral Style
```
<key>RequiredArguments</key>
<dict>
	<key>MaximumDeferrals</key>
	<integer>6</integer>
	<key>UptimeThreshold</key>
	<integer>10</integer>
	<key>NotificationThreshold</key>
	<integer>2</integer>
	<key>DeferralDuration</key>
	<integer>6</integer>
</dict>
```
This option set would result in users getting two Notification Center events and then four Normal Mode events before then entering Aggressive Mode (Notification events and Normal Mode events both add towards the Maximum Deferrals which is set to 6.) Users would be notified once their computer has been online for 10+ days, and Renew events would trigger ever 6 calendar hours.

## Strict Style
```
<key>RequiredArguments</key>
<dict>
	<key>MaximumDeferrals</key>
	<integer>6</integer>
	<key>UptimeThreshold</key>
	<integer>0</integer>
	<key>NotificationThreshold</key>
	<integer>2</integer>
	<key>DeferralDuration</key>
	<integer>0</integer>
</dict>
```

# Configuring OptionalArguments
You can pass any command supported by [SwiftDialog](https://github.com/bartreardon/swiftDialog) by either settings the key provided by Renew or by including them in an "Additional Options" key. 

See [this page](https://github.com/SecondSonConsulting/Renew/wiki/OptionalArguments) for specific details on what keys are available, or review the examples below.

## Neat and Tidy
```
<key>OptionalArguments</key>
<dict>
	<key>AdditionalDialogOptions</key>
	<string>--width 300 --height 400 --messagefont size=15 --position topright --ontop --messagealignment centre </string>
	<key>AdditionalNormalOptions</key>
	<string>--moveable</string>
	<key>MessageIcon</key>
	<string>SF=restart.circle</string>
	<key>RestartButtonText</key>
	<string>Restart Now</string>
	<key>DeferralButtonText</key>
	<string>Later...</string>
	<key>NoDeferralsRemainingButtonText</key>
	<string>Later...</string>
</dict>

```
This option set will resize the Renew dialog window to be much smaller and make it appear in the top-right corner. It sets the icon to an SF Symbol with default coloring, and it changes the language on the buttons to accomodate the smaller size. It also allows the window to be moveable, but only when Renew is in Normal Mode.

You likely want to adjust the font face and size as well, and this size window looks great with a banner image tailored to the same size.

## Using Different Options for Normal vs. Aggressive Mode
```
<key>OptionalArguments</key>
<dict>
	<key>AdditionalDialogOptions</key>
	<string>--ontop</string>
	<key>AdditionalNormalOptions</key>
	<string>--moveable --messagefont size=15</string>
	<key>AdditionalAggressiveOptions</key>
	<string>--messagefont size=15,color=red</string>
</dict>
```
This is an example of how layer the various options to get a desired effect. In this example, the `--ontop` option will apply to both Normal and Aggressive mode windows as well as the `--messagefont size=15`, while the `--moveable` option will only apply to Normal Mode windows, and `--messagefont size=15,color=red` will apply only to Aggressive Mode.

Because I want to pass the font size option to both Normal and Aggressive mode windows, but I want to pass the font color option only to Aggressive mode, I have to repeat the `--messagefont size=15` argument in both keys.

This is because `dialog --messagefont size=15 --messagefont color=red` is not a supported manner to pass arguments to SwiftDialog.