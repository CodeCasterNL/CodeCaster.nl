---
title: 'Presenting my cluster: the network'
date: '2026-12-13T18:00:00+01:00'
draft: false
description: My network used to be gigabit. It still is, but it used to be, too.
tags: [Home Network]
---

I've got fiber at home! Not just the ISP-issued fiber entering the Genexis FXP-100/MC ONT, but also on my backbone. I did it because my LXC migrations took too long. Did I mention our internet connection is a mere 200/200 Mbit? Bear with me.

<!--more-->

I had a couple of reasons to start upgrading my network:

* To speed up my backups and LXC/VM migrations.
* To go fully managed, in order to isolate my IoT network with VLANs.
* To experiment with fiber and faster networks.

My network used to consist out of a MikroTik hEX 5-ports gigabit router, extending the network into the home through TP-Link unmanaged 5- and 8-ports gigabit switches.

The exact topology was a pain from the get-go, because I only had one (1) empty pipe going up to the attic: the former gas pipe - we went all-electric when moving in, and that was the only remaining conduit running all the way upstairs. We fought the pipe a lot, broke some guiding wires and ultimately got _one_ CAT6 cable upwards (or downwards, depending on your perspective). There, a 5-ports switch distributed the network further to the guest room, where no wired clients will ever sit, and to the home office, where another switch listens. 

A while ago however, I pulled down another three empty conduits for future use. One such usage soon after became an upstairs breaker panel on which our home battery got installed, a topic for later. Another pipe got repurposed for fiber and two CAT6 cables, obsoleting the switch. 

## Goodies

Enter the new hardware. After long (long) consideration, my choice came down to:

* Router: the [MikroTik RB5009UG+S+IN](https://mikrotik.com/product/rb5009ug_s_in) at € 193
* Switches: 2x [Grandstream GWN7721](https://www.grandstream.com/products/networking-solutions/network-switches/product/gwn7721series) at €75 each
* Router to switch: a [Ubiquiti 50 cm DAC](https://eu.store.ui.com/eu/en/category/accessories-modules-fiber/collections/accessories-pro-direct-attach-cables/products/10gbps-direct-attach-cable) at € 16
* Between switches, utility closet to attic:
    * A 2-pack of [Ubiquiti UF-MM-10G-20 SFP+](https://techspecs.ui.com/unifi/accessories/10-gbps-multi-mode-optical-module?subcategory=accessories-modules-fiber) at € 44 
    * 15 meter of LC/LC OM3 fiber at € 15

That delivery looked something like this:

![Networking goodies, unboxed (excluding the 15m cable which was already installed at this point)](../../../images/2026/home-networking/networking-goodies.jpg)

Then add some 2.5G NICs (apart from one device, all devices were 1G) at around € 25 each and I seem to have spent around € 450 for ... slightly faster backups from server to server.

## Mounted

These devices are connected like this (diagram AI-generated): 

![Network diagram (ew, AI)](../../../images/2026/home-networking/networking-diagram.png)

Mounted in the utility closet:

![Networking devices: router, switch, PoE injector](../../../images/2026/home-networking/utility-closet-networking.jpg)

Oh, the beauty of diagrams and the ugliness of harsh reality. What you see in the last picture, top to bottom, left to right:

* Cable, aquamarine: the dual fiber optic cable.
* Cable, black: the Direct Attach Cable (DAC), connecting router and switch at 10 G.
The incoming Internet connection, yellow.
* Device, black: MikroTik RB5009 router.
* Device, grey: Grandstream GWN7721 switch.
* Device, white: UniFi PoE injector for the WiFi dish.
* Cables, grey: towards various servers or patch ports towards rooms in the house.

## MikroTik

I wrote a [short user review in Dutch at Tweakers](https://tweakers.net/productreview/374804/mikrotik-rb5009ug+s+in.html). The gist of it is that it's a great device with exactly the right amount and type of ports for my scenario. You might recognize the pictures.

If I'd had less bonding with my money and the MikroTik brand (I could just port my VLANs, DHCP scopes and firewall/NAT rules from the old router), I would have considered buying:

* [Ubiquiti UniFi Cloud Gateway Fiber](https://eu.store.ui.com/eu/en/category/cloud-gateways-compact/collections/cloud-gateway-fiber/products/ucg-fiber) - with two SFP+ cages, 4x2.5 Gbit and 1x10 Gbit it too has a lot of viable connections.


## Grandstream

This appears to be an AliExpress brand, marketed as if it's from the US, and I can see it currently disappear from local online stores, having been in them for less than a year. Bodes well for ongoing support and warranty. 

You get an afwul lot of hardware for the bucks, but the software is greatly lacking. Read my [writeup in Dutch at Tweakers](https://tweakers.net/productreview/374844/grandstream-gwn7721.html) again. See the images recycled there as well.

Alternatives considered:

* [TP-Link Omada ES210X-M2](https://www.omadanetworks.com/my/business-networking/omada-switch-agile/es210x-m2/) - if I didn't come across the GWN which was 33% cheaper.
* [MikroTik CRS310-8G+2S+IN](https://mikrotik.com/product/crs310_8g_2s_in) - but way more expensive, larger, and noisy according to reviews. Also appears to have a design defect, causing loose heatsinks. Ouch.

## Performance

Great. I get 2.5 Gbit bidirectional from and to two nodes on each side of the switches, meaning (if my calculations are correct) that switching at 20 Gbit goes well. I could test doubling it, if I had the hardware.
