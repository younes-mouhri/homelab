<img src="./assets/homelab.svg" width="100%" alt="Younes Mouhri · Homelab · Proxmox in a student residence" />

[Lab journal](./journal/README.md) · [Residence network assessment](./docs/residence-network.md) · [Roadmap](#where-i-want-to-take-it)

# My first homelab

I bought a used Lenovo Tiny for CA$300 to run Jellyfin and Immich. Then I started wondering how I'd even reach the thing from my laptop in a student residence. That's the part I'm most excited to figure out now.

## Where it started

In Packet Tracer and my [college networking labs](https://github.com/younes-mouhri/networking-labs), I could configure both ends of a link. In my dorm, I get a wall jack. Someone else manages everything on the other side.

**Can I break my lab network and still get back into Proxmox from my ThinkPad to fix it?**

> **Current status** · Hardware baseline recorded. Residence Ethernet and Proxmox installation are next.

## What's on my desk

| Component | Starting configuration |
| --- | --- |
| Server | Lenovo ThinkCentre M90q Tiny |
| CPU | Intel Core i5-10500T · 6 cores / 12 threads |
| Memory | 1 × 16 GB DDR4 · one slot free |
| Storage | Samsung 256 GB NVMe SSD |
| Networking | Intel I219-LM Gigabit Ethernet · Intel Wi-Fi 6 AX201 |
| Management laptop | ThinkPad X1 Carbon Gen 14 · Windows 11 / Fedora (dual boot) |

## First design · Keep management independent

I'll start offline. The plan is to connect the ThinkPad directly to the M90q over Ethernet, with a static IP on each end. Two Debian VMs will share a separate virtual bridge with no physical uplink.

```mermaid
flowchart TB
    laptop["ThinkPad · Windows 11 / Fedora"] -->|"Direct Ethernet · Web UI and SSH"| mgmt
    subgraph host["M90q · Proposed Proxmox VE host"]
        mgmt["vmbr0 · Management"]
        subgraph lab["Isolated lab"]
            direction LR
            server["Debian · DHCP server"] <--> bridge["vmbr1 · No physical port"]
            bridge <--> client["Debian · Test client"]
        end
    end
    classDef admin fill:#102842,color:#f5f9ff,stroke:#ff903d,stroke-width:2px
    class laptop,mgmt admin
```

That uses the M90q's only Ethernet port. The [residence network assessment](./docs/residence-network.md) tracks what I need to learn before choosing an internet connection for the lab.

## The first thing I'll break

I've configured DHCP on [Windows Server](https://github.com/younes-mouhri/windows-server-labs). This time I want to watch what happens on the wire when the server stops answering.

| Test | What I'll look for |
| --- | --- |
| Start both VMs on the isolated bridge | A complete DHCP exchange and a valid lease on the client |
| Stop the DHCP service, release the client lease and request a new one | DHCP Discover packets with no Offer, while I can still reach the Proxmox dashboard and SSH from my ThinkPad |
| Restart the service and repeat the request | A new lease and a packet capture showing the exchange that was missing |

I'll use Wireshark to compare captures from the isolated lab bridge. In the [lab journal](./journal/README.md), I'll record what I expected, what happened and how I verified the fix. If my first guess was wrong, I want that in the write-up too.

## Where I want to take it

- [x] Buy the server and record the hardware baseline.
- [ ] Check residence connectivity and test local access from both Windows and Fedora.
- [ ] Install Proxmox VE and verify management access after a reboot.
- [ ] Run the DHCP experiment and document the recovery.
- [ ] Test firewall rules between the lab and a separate services network.
- [ ] Set up backups and restore a VM from scratch.
- [ ] Learn Docker Compose with Jellyfin, then try Immich with a small test library.

Eventually, I'd like to be able to spend an evening breaking things in one VM while a movie keeps playing in the next one.
