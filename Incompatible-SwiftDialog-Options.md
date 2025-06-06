While nearly all swiftDialog options can be used along with Renew, some cannot as they interfere with default options.

For example: Renew uses swiftDialog button 3 (the infobutton) as the "Restart Now" option. This option is incompatible with `--buttonstyle center` and `--buttonstyle stack` because the infobutton is not available.

Other options like `--listitem` don't make sense in the context of Renew, and aren't going to be meaningfully supported.

Newly added swiftDialog options may or may not work properly with Renew. Test and contribute feedback via Github issues or on [Mac Admins Slack](https://macadmins.org).