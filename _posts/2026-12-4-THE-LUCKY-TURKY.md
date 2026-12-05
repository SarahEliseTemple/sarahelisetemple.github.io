---
title: 2026-11-10 - TRAFFIC ANALYSIS EXERCISE; THE LUCKY TURKEY
date: 2026-12-04 5:03:SS +/-TTTT
categories: [Malware Traffic Analysis, SUB_CATEGORIE]
tags: [TAG]     # TAG names should always be lowercase
---


###### This is an assignment from [https://www.malware-traffic-analysis.net/2026/11/10/index.html](https://www.malware-traffic-analysis.net/2026/11/10/index.html)

It's time to clock into my job as an analyst at a security operations center (SOC) for a Thanksgiving-themed gambling company.

I got the pcap for an alert about a NetSupport RAT on 93.152.209[.]36:443. 



Some given characteristics for this enviroment are:

    LAN segment range:  10.11.10[.]0/24   (10.11.10[.]0 through 10.11.10[.]255)
    Domain:  theluckyturkey[.]com
    AD environment name:  THELUCKYTURKEY
    Active Directory (AD) domain controller:  10.11.10[.]10 - LUCKYTURKEY-DC
    LAN segment gateway:  10.11.10[.]1
    LAN segment broadcast address:  10.11.10[.]255

I was given some questions by a senior security analyst to go off on.


    What is the date and start time of the NetSupport RAT traffic?
    What is the IP address of the infected Windows client?
    What is the MAC address of the infected Windows client?
    What is the host name of the infected Windows client?
    What is the user account name from the infected Windows client?

I started out putting `ip.src ==  93.152.209.36`
into the search bar of wireshark just to see what was coming from the infected device.
To see who started it I checked which time was coming in earlier with ip.dst.

10.11.10\[.\]147 started the convo with 93.152.209\[.\]36 at around 2026-11-10T18:22:07.509531000Z

The last bit of communication between the two was at 2026-11-10T20:24:25.096730000Z.

The infected windows has the ip address of 10.11.10\[.\]147 and the mac address of 00:12:f0:e5:17:43
\
