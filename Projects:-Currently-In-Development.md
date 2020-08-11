# Testers required for PiNode-XMR v4.xx.xx (Raspberry Pi version - other hardware versions to follow shortly)

### V4 New features

To reduce bloat to this document some features below have their own wiki to explain setup and use:


* [RPC Pay now active](https://github.com/monero-ecosystem/PiNode-XMR/wiki/RPC-Pay-Feature)
* [I2p Added with full server control and interface](https://github.com/monero-ecosystem/PiNode-XMR/wiki/i2p-Setup-and-Use)
* [tor command updated with more control over seed peer](https://github.com/monero-ecosystem/PiNode-XMR/wiki/tor-Setup-&-Usage)
* Hostname "pinodexmr.local" - Once installed PiNode-XMR is now reachable from the browser of a locally networked device on [pinodexmr.local](http://pinodexmr.local)
* [IP2GEO - clearnet node location mapping (An extra aesthetic project)](https://github.com/monero-ecosystem/PiNode-XMR/wiki/IP2GEO)
* Updater available that maintains your underlying OS and dependencies for security updates. (sudo apt update && sudo apt upgrade -y) (Terminal Menu)
* Toggle tor service on/off (Terminal Menu)
* Every Updater menu now has the option to "Force Update". For advanced users this allows you to update to the latest versions immediately. This also allows you to overwrite a suspected malfunctioning component (like a factory reset) for PiNode-XMR, Monero or the Block Explorer. For support reasons this returns a user to a known basic setup. Note: All variables such as peers, ports, bandwidth settings, addresses etc are kept.
* More Updater improvements: Updates to PiNode-XMR are taken from this github rather than stored locally. This allows for more development flexibility and faster fixes to every device if needed. Once every device has updated to this version (when officially released) I expect far fewer support requests due to differences between peoples versions.
* Master password setting now follows standard OS rules

I expect a 1 week testing phase before release (proposed Sunday 16th August) should suffice as most standard functions and installers haven't required updating.

### To try the new version:
From the web terminal/command line on a PiNode-XMR device

`wget -O - https://raw.githubusercontent.com/monero-ecosystem/PiNode-XMR/Development-Raspbian/update-pinodexmr.sh | bash`

Note: To revert back to PiNode-XMR v3.xx.xx from this development branch simply select "Update PiNode-XMR" from the terminal menu. It still links back to the previous version. All variables you've set will be saved.

### Areas of special interest

With this update we are specifically interested in testing and proving the functionality of RPC_Pay and the new tor settings.

* RPC_Pay: General feedback required. Does it remember your client ID+credits between sessions successfully?
* tor - Settings updated allow external tor RPC wallet connections and tx broadcast which users previously had issues with.[Please see the PiNodeMR tor wiki page on how this now works and check my changes.](https://github.com/monero-ecosystem/PiNode-XMR/wiki/tor-Setup-&-Usage)
* Bonus - I2P p2p is working on my test unit fine. This would allow RPC wallet connections via clearnet, PiNode-XMR will then bridge a tx you create over I2P. I haven't yet got a .b32 RPC connection solution. General feedback on this new function would be great.

### Report bugs to:
PiNode-XMR GitHub - [Create New Issue](https://github.com/monero-ecosystem/PiNode-XMR/issues/new)

[https://www.reddit.com/r/pinode/](https://www.reddit.com/r/pinode/)

[Telegram](https://t.me/PiNodeXMR) - We may move to private chat to avoid spamming the entire group.



### Future updates/next step:
This is a mostly function driven update with lots of new features. I am aware the interface now looks cluttered and has lots of room for visual improvements so I'm taking a web development course to improve this and am aiming for that new-look release before the end of the year.