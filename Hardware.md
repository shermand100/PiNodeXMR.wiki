![PiNode-XMR logo](https://github.com/monero-ecosystem/PiNode-XMR/blob/master/Screenshots/PiNode-XMR%20logo.jpg)

# Hardware

The creation of the PiNode-XMR self install script has now allowed the project to break free of the limitations of the Raspberry Pi platform.

As of April 2020 PiNode-XMR can be built on top of any ARM based single board computer running [Ubuntu Server LTS OS](https://dl.armbian.com/) *(link to Armbian official download site)* or for Raspberry Pi via the official disk imager available from [RaspberryPi.com Disk Imager](https://www.raspberrypi.com/software/) . Where possible, as the project runs 'headless' the minimal/lite/server versions were used.

### Confirmed

| Device          | Base disk Image | Tested?|   Status  | Build time        | Notes |
| :--------------:| :-------------: |:------:| :------:  |:-----------------:|:-----:|
| Raspberry Pi 3b+| [Ubuntu Server 22.04 LTS 32bit](https://ubuntu.com/download/raspberry-pi)   | ✅ | ✅ |Approx 8hrs|     32bit OS Req for Pi3. This will allow use of BlockExplorer. No P2Pool.   |
| Raspberry Pi 4  | [Ubuntu Server 22.04 LTS 64bit](https://ubuntu.com/download/raspberry-pi)   | ✅ | ✅ |Approx 4hrs|         |
| Rock 64 | [Armbian_20.05.1_Rock64_focal_current_5.4.43 or Armbian_21.08.1_Rock64_focal_current_5.10.60](https://www.armbian.com/rock64/)  | ✅| ✅|Approx 4 hrs | Requires 4GB RAM. For 2GB model, enable swap file must be selected in install menu. Disk images may be found in 'Archived' section of Download page.|
| RockPro64 | [Armbian_22.02_Rockpro64_jammy_5.16](https://www.armbian.com/rockpro64/)  | ✅| ✅|Approx 4 hrs |V.Rare cases of sync instability. See https://github.com/monero-ecosystem/PiNode-XMR/issues/88 |
| Odroid XU4      | [Armbian_22.05_Odroid XU4/HCx_jammy_5.4.y](https://www.armbian.com/odroid-xu4/) | ✅ | ✅ |Approx 4hrs (30mins light-mode)| 32bit device, Recommend light-mode.   |
| Odroid HC1      | [Armbian_22.05_Odroid XU4/HCx_jammy_5.4.y](https://www.armbian.com/odroid-xu4/) | ✅ | ✅ |Approx 4hrs (30mins light-mode)| 32bit device, Recommend light-mode. https://github.com/monero-ecosystem/PiNode-XMR/issues/17  |
| Odroid HC2      | [Armbian_22.05_Odroid XU4/HCx_jammy_5.4.y](https://www.armbian.com/odroid-xu4/) | ✅ | ✅ |Approx 4hrs (30mins light-mode)| 32bit device, Recommend light-mode. https://github.com/monero-ecosystem/PiNode-XMR/issues/17  |
| Rock Pi 4      | [Armbian_22.05_Odroid XU4/HCx_jammy_5.15.y](https://www.armbian.com/rockpi4/) | ✅ | ✅ |Approx 4hrs|   |


### Also Compatible (but so far untested)

Devices with less than 2GB RAM may still be compatible if augmented with a 2GB swap-file. You will be given the opportunity to create this swap file during installation.

The following list of devices will require members of the community to participate in the testing and feedback process. The goal is to move devices from the table below to the confirmed table above.


| Device          | Base disk Image | Tested?|   Status  | Build time        | Notes |
| :--------------:| :-------------: |:------:| :------:  |:-----------------:|:-----:|
| Orange Pi Plus 2E| [Armbian_22.02_Rockpro64_jammy_5.16](https://www.armbian.com/orange-pi-plus-2e/)  | ✅  | ✅ | Approx. 4-6 hours  | Community tested by @dalecooper for PiNodeXMR v4 - requires re-test for v5  |
| Any device listed here| [Table of Armbian_22.02_Rockpro64_jammy_5.16 devices](https://www.armbian.com/download/)  | PENDING| ❓        |❓                 |     |



#### I'd love to hear from other users of their installation experience. Including devices not listed above or variants of. If you would like to contribute by being a tester please see [https://github.com/monero-ecosystem/PiNode-XMR/issues/3](https://github.com/monero-ecosystem/PiNode-XMR/issues/3) and leave your results there as a comment or the usual means via the PiNode-XMR [Reddit](https://www.reddit.com/r/pinode/) or [telegram](t.me/PiNodeXMR)

***

# Considerations:

### Compatible USB Adapters when attaching HDD/SSD/NVMe

[It's been highlighted](https://www.reddit.com/r/pinode/comments/m1s3dw/xmr_node_freezing_after_an_hour/) by a user that USB mounting and system freezing issues can be caused when a device such as a Raspberry Pi tries to use a data protocol for increased speeds on USB3 that some USB adapters can't support.

This is reported on Raspberry Pi forums but could affect other Linux variations too.

A substantial list of good and bad adapters [can be found externally here](https://jamesachambers.com/raspberry-pi-4-usb-boot-config-guide-for-ssd-flash-drives/)

If you already own a USB adapter you intend to use and either experience data error symptoms or wish to pre-empt against them there is a [simple step to force an older protocol](https://www.raspberrypi.org/forums/viewtopic.php?f=28&t=245931&sid=cccb62295e4e3070f44ec3e8eb634e7d).

***

## Whilst I've got your attention: (Hardware related)

Take a bit of time to plan your build.

You'll see some fairly serious builds out there made by committed tinkerers. These look great and run great but the price tag of the build can put a lot of people off. This in most cases isn't necessary...

In it's simplest and cheapest form this will run on a Raspberry Pi with a 256GB MicroSD card (or 64GB card if running a pruned node), but I should re-iterate the piece on limitations on the main page. If you are creating a lower budget build with older hardware your best experience with this project will be if you can copy an already sync'd blockchain from your main PC/Laptop to give your single board computer a good head-start. It is super simple to do with free software such as [WinSCP (free)](https://winscp.net/eng/index.php). Just drag and drop over your network.

The next cheapest and best performance upgrade for the money you can do is to ditch MicroSDs at the first opportunity. Where possible if your device can support "USB boot" so everything (Operating system and blockchain) can be all loaded onto USB storage then your system will last longer and run faster. USB2 is faster than MicroSD and USB3 is best. HDD is better than MicroSD, and SSDs and NVMe's are best. It's all down to cost.
In most cases you can use your standard SD card imaging software to write as you usually do but to a USB drive instead. Just google for the instructions for your hardware.