---
title: 'Presenting my cluster: the oldest server'
date: '2026-12-20T11:00:00+01:00'
draft: false
description: Recycling is an art, part two.
tags: [Home Network, Proxmox]
---

There's one host dating back to 2012, so it has seen some action.

<!--more-->

It's the HP Proliant MicroServer N40L, a bulky block with room for four 3.5" hard drives and a 1.5 GHz AMD Turion II Neo N40L dual-core processor. Back then it was the shit, and it has ran Windows Home Server 2011, VMWare ESXi 6.5 and Ubuntu Server twenty-something. 

It has been a file server, a print server, a Team Foundation Server and SQL Server and also a virtualization platform.

![One of the 2012 pictures of the HP N40L. Look how cute and tiny it seems. It isn't. It's heavy and bulky.](../../../images/2026/home-networking-old-server/nas-harddisk-640.jpg)

It's got an onboard, bootable USB port and a DVD drive to install server software. Luckily you can unplug the DVD drive and connect some writable storage to its wiring, while installing the OS from USB, for which it's got plenty ports. User Defiance donated a SlimSATA bootdisk of 64 GB (thanks!), so now I don't have to wait ages anymore until the USB stick gets written to during installation or read from during boot:

![Opened up, showing DVD drive SATA cables](../../../images/2026/home-networking-old-server/hpn40l-open-no-bootdisk.jpg) 
![HP N40L with SlimSATA bootdisk](../../../images/2026/home-networking-old-server/hpn40l-jedec-mo-297-bootdisk.jpg)

Right now, it's got Wake-On-Lan enabled and is powered off by default. I intend to use it as a boot-backup-shutdown machine where other servers can dump their data.

