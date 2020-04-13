## This page is to keep users informed of what is in the pipeline for the next release. It will be rather informal as a show and tell. Feedback is welcome to guide these in-progress features to a releasable version.

All prototyping is done on a Raspberry Pi3b+ and so should be compatible with higher spec SBC's.

# I2P

This I believe will stay in the experimental stage into it's release. Where I try to keep things as simple as possible to not intimidate new users, I2P looks as though it will require advanced setup for the foreseeable future.

### My current progress:
* Through console/terminal I can install I2P, configure web login from LAN and start I2P. (This can easily be scripted to install from PiNode-XMR "Extra Network Tools" Menu)
* Then through Web-UI I can get I2P server/router running plus created the SOCKS tunnel. 
* I2P managed by Web UI on port 7657.

![I2P console](https://github.com/monero-ecosystem/PiNode-XMR/blob/Development-Raspbian/Screenshots/I2P-console.png)

Once your hidden service and tunnel is set up, you can take these settings to the new section in the "Advanced settings" tab.

![I2P PiNode-XMR advanced settings](https://github.com/monero-ecosystem/PiNode-XMR/blob/Development-Raspbian/Screenshots/I2P-xmr-settings.png)

PiNode-XMR Node status will read as normal, as will it's systemd status.

I'm currently needing some help and at work stop with I2P. I just cannot get the node to "Handshake" with another I2P node. The handshake fails, and so I assume it finds the I2P node but encounters an auth problem. It's kind of promising it got to the handshake stage (it found the node) but without this first connection my node cannot be "seeded" with more peers. So I'm left with a stable IPv4 node until resolved. More testing and research needed.

# IP2GEO Tools

So for a while now you've had a few text format status boxes that show recently seen peers on the "connection status" page. These nodes, "white" as they're referred to have their info shared across the network to help keep everyone connected. The current display is a little dull and not easy to look at as a list of IPs and node ID's.

 So I've had a play with how to locally produce a low-spec version of [monerohash.com/nodes-distribution.html](https://monerohash.com/nodes-distribution.html).

The Monerod command --print-pl outputs up to 1000 Nodes in a format like this:

white      0000000036fb6b51          116.203.42.1:18080        18089 -     181  d0.h10.m13.s22
white      00000000a3172789          24.15.134.1:18080         -     -     0    d0.h7.m43.s54
white      00000000c6ea5a0b          192.99.232.2:18080        -     -     0    d0.h13.m39.s36
white      000000003d0cd31c          73.234.126.3:18080        -     -     0    d1.h20.m12.s37
white      00000000985823e4          69.167.12.4:18080         -     -     0    d2.h2.m26.s0
white      00000000029a4470          198.84.175.4:18080        -     -     0    d1.h22.m14.s49
white      000000000273d141          204.8.15.5:18080          -     -     0    d0.h15.m18.s49
white      000000006a458090          73.205.45.5:18080         -     -     0    d0.h2.m10.s28
white      00000000304bea5d          212.51.159.5:18080        -     -     0    d1.h14.m11.s27

From this you can extract the IP, and run it through a database to extract info of what is likely* to be a nodes Country, Region, City, ISP, Lat&Long.
On a free database (such as what MaxMind.com offer) it's reported that it gives accurate results to a country level at 90% or more for developed countries, with city level accuracy at 75%. I2P, tor, or nodes run on a virtual service (rented data centre) would not disclose the location of their true owner.

These data centres can be seen as red clusters on the maps that are produced.

Anyway a sample of the results:

![IP2Geo Sample](https://github.com/monero-ecosystem/PiNode-XMR/blob/Development-Raspbian/Screenshots/IP2GEO-sample.png)

As you can see the quality reduces as the map is brought in tighter on a location, and resolution cannot be increased any higher on a Raspi3 due to RAM limits.

At the bottom of the page is the result of another script that produces the data that was used for the map into a CSV database with <TAB> separated values. This is a format that is very well suited for importing into spreadsheets where you can manipulate as you wish, (Pie charts of country distribution for example).

To create this page:
* IP location database (updated weekly - free with signup) https://dev.maxmind.com/geoip/geoip2/geolite2/
* The map plotting script which was the base https://github.com/pieqq/PyGeoIpMap
* Produces the CSV file at the end of the page https://pypi.org/project/ip2geotools/

If anyone has experience of a better method let me know.

Note: I cannot include the MaxMind GeoLite2 database with my releases due to licencing. To use these tools you will need to obtain the DB from their site yourself, it's free though.


