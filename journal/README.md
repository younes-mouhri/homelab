# Lab journal

[Homelab](../README.md) · [Residence network assessment](../docs/residence-network.md) · [Entry template](./template.md)

I want a record of the decisions I made while I still remember why I made them. I'll keep the original observations here and add a follow-up if a later test changes my mind.

## 001 · One Ethernet port, two jobs

**December 2026 · Hardware baseline recorded · Network tests pending**

I made sure the Tiny had Wi-Fi in case the Ethernet jack in my room didn't work. Then I realized I was asking the same Ethernet port to do two jobs. I wanted a direct cable to my ThinkPad for management and a wired connection to the wall for internet access.

### What I checked

Before replacing Windows, I ran a quick UserDiag check on the M90q. These are the numbers I want to keep for comparison after the lab has been running for a while.

| Observation | Baseline |
| --- | --- |
| Processor | i5-10500T · 6 active cores / 12 threads |
| Memory | One 16 GB DDR4 module, one empty slot |
| Samsung 256 GB NVMe | 84% reported remaining life, 11,343 power-on hours |
| CPU package | 71 °C peak, no thermal throttling recorded |
| Network interfaces | Intel AX201 recorded traffic. Intel I219-LM recorded none. |

I didn't have an Ethernet cable for this test. The diagnostic tells me Windows detected the adapter. The wall jack is still an open question.

### Decision

I'll separate the tests. First I'll check residence Ethernet using just the laptop, if permitted. Then I'll unplug from the wall and test a direct link to the Tiny. I can work on local management even if the residence connection needs more setup.

### How I'll know it worked

After installing Proxmox, I'll try the dashboard and SSH from Windows, reboot the ThinkPad into Fedora, and repeat. Then I'll reboot the host and check that I can get back in with the residence uplink disconnected.

**Original next step** · Record the [wired baseline](../docs/residence-network.md). I ended up checking the laptop first.

## The subnet was already taken

**002 · 23 December 2026 · Design change before installation**

I was so focused on what the network in my building might block that I almost missed a problem on my own laptop.

### What changed my mind

I had a private `/24` in mind for the cable between my ThinkPad and the Tiny. When I ran `ipconfig /all`, I found that VMware's VMnet1 was already using that entire prefix. VMnet8 had a second `/24`. Both adapters were up, even though the laptop had no physical Ethernet adapter connected.

I could have picked a different host address and still had the same problem. Windows would have two connected routes for the same subnet, one towards VMware and one towards the cable. I caught the overlap on paper before I configured the link.

### Decision

I'll leave VMware alone and pick a separate `/30` after checking the routes in Windows and Fedora. A smaller subnet fits the two endpoints. What prevents the conflict is choosing a range that doesn't overlap.

I also changed the order of the tests from entry 001. The Tiny already has an Ethernet port, so I can check the wall jack under Windows before I borrow or buy an adapter for the ThinkPad.

### What would count as a fix?

With the cable connected directly to the Tiny, the laptop should select the wired interface for the management address. I'll verify that I can open the dashboard and a fresh SSH session from each OS, then repeat after a host reboot. Those checks are still pending.

## One SSD, two storage entries

**003 · 25 December 2026 · First look at Linux storage**

I bought the Tiny with one 256 GB SSD. When Proxmox showed me `local` and `local-lvm`, I figured they were two partitions. So I opened the shell on `pve01` to see where my first Debian VM would actually live.

`lsblk` and `pvs` led me to one partition, `/dev/nvme0n1p3`. Linux's Logical Volume Manager (LVM) uses it as a **physical volume**. Its space goes into a **volume group** called `pve`, which I can divide into **logical volumes**.

```mermaid
flowchart TD
    P["NVMe partition 3"] --> G["pve · 237.47 GiB"]
    G --> R["root · 69.4 GiB"]
    G --> S["swap · 8 GiB"]
    G --> D["data · 141.2 GiB thin pool"]
    R --> L["local · /var/lib/vz"]
    D --> V["local-lvm · VM disks and containers"]
```

`vgs` showed 16 GiB still unallocated. I checked `lvs`, `df -h` and `/etc/pve/storage.cfg` to connect the diagram to the dashboard.

- **Debian installer** — I'll upload the ISO to `local`, a directory that shares space with Proxmox itself.
- **Debian VM** — I'll create its disk on `local-lvm`. Thin provisioning means a 100 GB virtual disk with 15 GB written to fresh blocks uses roughly 15 GB of pool space.

**What clicked for me** — I could back up the VM to `local` and still lose both copies if the SSD dies. I'll need a copy on another device and a test restore.
