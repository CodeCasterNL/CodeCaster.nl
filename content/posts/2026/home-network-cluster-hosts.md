---
title: 'Presenting my cluster: the hosts'
date: '2026-12-12T20:50:00+01:00'
draft: false
description: Recycling is an art.
tags: [Home Network, Proxmox]
---

In this post I'll show my home network setup, or at least the host side of things.

<!--more-->

A brief list of machines:

| Name      | Task                            | Brand & Type                  | Specs
|-----------|---------------------------------|-------------------------------|-------
| Proxmox01 | Workhorse, shared storage       | Minisforum NAD9               | i9-12900H, 32 GB DDR4, 512 GB NVMe, 2x250 GB SATA-SSD
| Proxmox02 | Fileserver                      | Fractal Design Node 804       | Asus Prime N100I-D D4, 16 GB DDR4, 1 TB NVMe, 3x8 TB SATA-HDD
| Proxmox03 | Quorum, temp migration target   | Intel NUC5CPYH                | Celeron N3050, 4 GB DDR3, 40 GB SATA-SSD
| PBS01     | Proxmox Backup Server           | Lenovo ThinkCentre M70q Gen 3 | i7-12700T, 32 GB DDR4, 256 GB NVMe, 5 TB SATA-HDD

As you see I'm not one to pretend to care for mythology or history; my host names are practical and incremental. Most machines have been acquired a while ago and gotten repurposed as time went by; only Proxmox02 was purposely rebuilt for its task. 

## Proxmox01

This one was once bought and intended as a workstation, but the delivery kept being delayed. It ended up sitting idle as an overpriced media player, until I repurposed it as the primary Proxmox node. It's got 20 cores and 32 GB of RAM, so plenty of headroom to run some containers and VMs.

![NAD9 with adapter, from earlier review on Tweakers](../../../images/2026/home-network-cluster-hosts/nad9-review-adapter.jpg) ![NAD9 - Mounting dual SSDs](../../../images/2026/home-network-cluster-hosts/nad9-dual-ssd.jpg)

It has room for two SATA SSDs (or HDDs if you insist), which I mounted: 250 GB each, in ZFS mirror, hosting my "fusion" shared filesystem for containers and VMs to use.

## Proxmox02

The Fractal Design Node 804 can house 8 HDDs, and currently has 3 of 8 TB each. The mini-ITX board hosts an N100 CPU. Since the board's only got one SATA port, I've added a DeLock 4-port SATA PCIe-card (Asmedia ASM1064 chipset). This serves two of the three disks that together form a ZFS raidz1 set, the other one connected to the mainboard. 

![Proxmox02 motherboard, SATA card and NIC](../../../images/2026/home-network-cluster-hosts/fileserver-sata-nic.jpg)

It also got expanded with an [M.2 NIC at 2.5 Gbit](https://www.amazon.nl/dp/B0F3XB8KVK), but that's a story for another day.

![PCI slot cover sacrificed for NIC port](../../../images/2026/home-network-cluster-hosts/m2-nic-slot-cover.jpg)

## Proxmox03

Very old media player. Basically only functions as third voter, tie-breaker, quorum node.

![NUC](../../../images/2026/home-network-cluster-hosts/intel-NUC5CPYH.avif)

## PBS01

Proxmox Backup Server running on a Lenovo ThinkCentre. This was the workstation that got delivered next day, as opposed to the NAD9 that's now Proxmox01. This machine's seen some heavy development usage for a couple of years, but now is retired to receive, encrypt and send backups. I'll write a post or two about that setup later. 

![Lenovo ThinkCentre](../../../images/2026/home-network-cluster-hosts/thinkcentre-overview.jpg) 

Contains a 5 TB 2.5" SATA-HDD, too thick to fit the regular bracket, so I got a custom 3D-printed one (thanks!).

![Custom printed HDD bracket to fix that thick disk](../../../images/2026/home-network-cluster-hosts/thinkcentre-hdd-bracket.jpg) ![Custom Lenovo ThinkCentre HDD bracket](../../../images/2026/home-network-cluster-hosts/thinkcentre-insides.jpg) ![HDD bracked and HDD fitted](../../../images/2026/home-network-cluster-hosts/thinkcentre-hdd-fitted.jpg)

This machine too got a 2.5 Gbit NIC upgrade through its M.2 slot:

![M.2 NIC (ribbon cables)](../../../images/2026/home-network-cluster-hosts/thinkcentre-nic-mainboard.jpg) ![M.2 NIC (rear end)](../../../images/2026/home-network-cluster-hosts/thinkcentre-nic.jpg)

