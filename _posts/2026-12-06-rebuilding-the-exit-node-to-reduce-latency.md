---
title: Rebuilding the exit node to reduce latency
date: 2026-12-06 16:29
categories: [Remote Shack]
tags: [flex-6400, remote, ansible, debops]
---
![Attempt at drawing](/assets/img/smartlink-vps.drawio.png)
Back in [this post]({% post_url 2024-10-26-using-smartlink-to-access-my-remote-shack %}), I detailed how I built 
an [IONOS](https://ionos.co.uk) Virtual Private Server to act as the exit node from my remote shack. 
The exit node was needed because the remote shack could not be accessed directly over the Internet because: 
- *initially* the remote shack's router was not connected directly to the internet, but was instead connected to somebody else's LAN - which meant there was double NAT'ing taking place; and 
- *now* the host LAN uses [StarLink](https://starlink.com) as its Internet Service Provider.

The idea of providing HTTP access has gone away now that I have management access via [Zerotier](https://zerotier.com),
so I have reduced the Exit Node down to being just an access point for [SmartLink](https://helpdesk.flexradio.com/hc/en-us/search/click?data=BAh7DjoHaWRsKwib30WOShk6D2FjY291bnRfaWRpA51wAToJdHlwZUkiDGFydGljbGUGOgZFVDoIdXJsSSJcaHR0cHM6Ly9oZWxwZGVzay5mbGV4cmFkaW8uY29tL2hjL2VuLXVzL2FydGljbGVzLzI3ODA4MDA1MjE4MjAzLUhvdy10by1TZXQtVXAtU21hcnRMaW5rBjsIVDoOc2VhcmNoX2lkSSIpNmE5OTJjNWEtZmNjYi00N2IwLWI3OGMtMDEwZDc2N2YyMGJiBjsIRjoJcmFua2kGOgtsb2NhbGVJIgplbi11cwY7CFQ6CnF1ZXJ5SSIOc21hcnRsaW5rBjsIVDoScmVzdWx0c19jb3VudGka--f2bea4df759c0bc0a3016fb2772c6fd6ce4ba6ca) traffic.
I've also dispensed with access via [44net Cloud](https://44net.cloud) as the latency is horrible.

Sticking with my desire to be able to rebuild the VPS *at the the drop of a hat* if it ever gets hacked or corrupted,
I expanded the [Debops](https://debops.org) configuration. It's now really just the [ferm](http://ferm.foo-projects.org/) configuration.
I'll post about that separately.

I also spent some time optimising the [Wireguard](https://wireguard.com) VPN to reduce latency and maximise throughout.

I used  `ping` to establish the maximum data packet size that could transit the VPN without requiring any fragmentation.
The [Maximum Transport Unit (MTU)](https://en.wikipedia.org/wiki/Maximum_transmission_unit) on an Ethernet LAN is 1500 bytes.
Wireguard uses 60 bytes of that for its overhead over [IPV4](https://en.wikipedia.org/wiki/IPv4), or 80 bytes over [IPV6](https://en.wikipedia.org/wiki/IPv6).
Conservatively, that's 1420 Bytes *if* the WAN portion of the link can support it.
Starlink can, but an ADSL link using PPoE cannot (1412); neither can LTE or some double-NAT'ed links (1400 or less).

To establish the maxmimum MTU the WAN link can support, run the following:

    ping -M do -s 1472 <public-IP-of-the-VPN-server> (Note: not the VPN address)

*1472 is 1500 - 28 for the ICMP overhead.*

In my case:

    ping -M do -s 1472 monday.m5kvk.org

If this doesn't work, reduce the size until it does.
For me, 1472 worked because Starlink can take full 1500 byte MTUs.

As a double check, I then ran a similar check over the VPN

    ping -M do -s 1392 <vpn-ip-of-the-vpn-server> *1420 - 28 for the ICMP overhead*

Again, in my case:

    ping -M do -s 1392 10.10.0.1

Luckily, this worked too.

To fix this in place, I did two things:

* At the remote end, I modified the config on the [Teltonika](https://www.teltonika-networks.com/) router to fix the MTU at 1420
* I did the same with the Wireguard config at the Exit VPS by adding `MTU = 1420` to `/etc/wireguard/wg0.conf`
