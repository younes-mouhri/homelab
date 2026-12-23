# Building my first homelab in a student residence

I bought a second-hand Lenovo Tiny for CA$300 because I wanted to host my photos with Immich and stream movies with Jellyfin. Somewhere between watching Proxmox tutorials and figuring out how to connect the server in my dorm, I got more excited about the networking.

In my [Cisco labs](https://github.com/younes-mouhri/networking-labs), I could plug a console cable into the router, check the configuration and change it. In residence, I get an Ethernet jack. Someone else manages everything on the other side.

**Can I break my lab network and still get back into Proxmox from my ThinkPad to fix it?**

That's the first thing I want to prove.

> **Current status** · I ran a quick hardware check under Windows. Testing the residence Ethernet connection and installing Proxmox VE are still ahead.

## What's on my desk

| Component | Starting configuration |
| --- | --- |
| Server | Lenovo ThinkCentre M90q Tiny |
| CPU | Intel Core i5-10500T · 6 cores / 12 threads |
| Memory | 1 × 16 GB DDR4 · one slot free |
| Storage | Samsung 256 GB NVMe SSD |
| Networking | Intel I219-LM Gigabit Ethernet · Intel Wi-Fi 6 AX201 |
| Management laptop | ThinkPad X1 Carbon · Windows 11 |

I chose the Wi-Fi model as a fallback because I haven't tried the wall jack yet. Before I plan around a wired connection, I'll check what the residence allows and whether my laptop needs to register or sign in. I'll document how it gets an IP address and DNS settings without publishing residence network identifiers.

## First design · Keep management independent

I want to start with a setup I can manage even with the internet disconnected. I'll try a direct Ethernet link between my ThinkPad and the M90q, with a static IP on each end. The lab VMs share a separate virtual bridge inside Proxmox.

```mermaid
flowchart TB
    laptop["ThinkPad"] -->|"Direct Ethernet · Web UI and SSH"| mgmt
    subgraph host["M90q · Proposed Proxmox VE host"]
        mgmt["vmbr0 · Management"]
        subgraph lab["Isolated lab"]
            direction LR
            server["Debian · DHCP server"] <--> bridge["vmbr1 · No physical port"]
            bridge <--> client["Debian · Test client"]
        end
    end
```

That uses the M90q's only Ethernet port. For this first test, the residence uplink stays disconnected. How to add internet access while keeping management private is the next design decision.

## The first thing I'll break

I've configured DHCP on [Windows Server](https://github.com/younes-mouhri/windows-server-labs). This time I want to watch what happens on the wire when the server stops answering.

| Test | What I'll look for |
| --- | --- |
| Start both VMs on the isolated bridge | A complete DHCP exchange and a valid lease on the client |
| Stop the DHCP service, release the client lease and request a new one | DHCP Discover packets with no Offer, while I can still reach the Proxmox dashboard and SSH from my ThinkPad |
| Restart the service and repeat the request | A new lease and a packet capture showing the exchange that was missing |

I'll use Wireshark to compare captures from the isolated lab bridge. For each test, I'll document what I expected, what actually happened and how I verified the fix. If my first guess was wrong, I want that in the write-up too.

## Where I want to take it

- [x] Buy the server and record the hardware baseline.
- [ ] Document residence connectivity and choose a private management path.
- [ ] Install Proxmox VE, build the two bridges and run the DHCP experiment.
- [ ] Test firewall rules between the lab and a separate services network.
- [ ] Set up backups and restore a VM from scratch.
- [ ] Learn Docker Compose with Jellyfin, then try Immich with a small test library.

Eventually, I'd like to be able to spend an evening breaking things in one VM while a movie keeps playing in the next one.
