# How is this project constructed? / Why all these github branches?
## This page aims to give an insight into how this project manages it's branches and file structure.

This project can look daunting but I assure you it's not. We just don't use the github branches strictly as they were probably intended but it works for us at the moment.

View images in new tab to view text/zoom.
* [How does PiNodeXMR install itself?](https://github.com/monero-ecosystem/PiNode-XMR/wiki/Contributing-and-Project-Structure#so-how-does-pinodexmr-install-itself)
* [When I click "Start Node" What's happening?](https://github.com/monero-ecosystem/PiNode-XMR/wiki/Contributing-and-Project-Structure#when-i-click-a-start-node-button-whats-going-on)
* [When I select "Update Monero" How does it do that?](https://github.com/monero-ecosystem/PiNode-XMR/wiki/Contributing-and-Project-Structure#when-i-select-update-monero-from-the-terminal-menu-whats-happening)

**Master** holds our highest level variables that PiNodeXMR devices reach out to for updates. Things like the Monero project github release number (release_v0.18), latest PiNodeXMR, Monero, BlockExplorer or P2Pool version numbers. This allows me as the project manager to update these values when required so your device can compare against them to see if you can update. Master branch is used because these values are applicable to all PiNodeXMR devices, regardless of what OS the project is based on.
There are then a few images on this branch for the purposes of hosting for the wiki or user support.

_We then have 2 legacy and one current Branch:_

### Current branch: [Ubuntu 20.04](https://github.com/monero-ecosystem/PiNode-XMR/tree/ubuntuServer-20.04)


We made the move to exclusively use Ubuntu LTS branches. It's labelled as 20.04 but 22.04 is just as compatible. This base image is widely available to most hardware (Raspberry Pi, RockPro64, Rock pi, Odroid and HardKernel devices)

### Raspbian Install & Armbian Install (Obsolete branches)

We used to be based on Debian and the Raspberry Pi OS so these 2 branches were for those slightly different versions of PiNodeXMR but were mirrors in terms of all features and support. They ran concurrently.
I look to delete these branches perhaps at the end of 2022 as that should have been sufficient time for users to migrate to the Ubuntu branch of this project. We moved away from Debian as their 2 year release schedule became problematic on each occasion of users straddling old and new.


### All other branches are temporary and for the purposes of merging new features into the Ubuntu 20.04 branch


# So how does PiNodeXMR Install itself?
A user should install the latest Ubuntu 22.04 LTS server image for their device (single board computer, or AMD64 device - laptop/desktop) Then when `wget -O – install.pinodexmr.co.uk | bash` is run, the following happens...

![PiNodeXMR Install process](https://github.com/monero-ecosystem/PiNode-XMR/raw/master/Screenshots/devCharts/installPiNodeXMR.png)

# When I click a "Start Node" button, what's going on?

![Start Node Process](https://github.com/monero-ecosystem/PiNode-XMR/raw/master/Screenshots/devCharts/startMoneroFromClick.png)

# When I select update Monero from the terminal Menu, what's happening?

![Update Monero](https://github.com/monero-ecosystem/PiNode-XMR/raw/master/Screenshots/devCharts/updateMonero.png)