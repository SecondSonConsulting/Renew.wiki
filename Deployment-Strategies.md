There are many ways to configure Renew to behave right for your environment. This page is meant to show examples of how to use the configuration profiles to change the behavior to suit your needs.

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