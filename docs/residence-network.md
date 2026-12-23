# Residence network assessment

[Homelab](../README.md) · [Lab journal](../journal/README.md)

**Question** · Can I manage the M90q from either OS on my ThinkPad, even when the residence connection is unavailable?

## Windows baseline · 23 December 2026

I collected the following on the **ThinkPad**. These commands only read local configuration.

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed, InterfaceDescription
Get-NetIPConfiguration -InterfaceAlias "Wi-Fi"
ipconfig /all
```

| Observation | What I can conclude |
| --- | --- |
| Intel BE211 up at 400 Mbps | Windows reported the wireless link rate. I haven't measured internet throughput. |
| DHCP enabled, IPv4 lease and default gateway present | The Wi-Fi interface had a private IPv4 address on a `/26`. The gateway was in the same subnet. |
| DHCP and DNS listed the same address outside that subnet | Both entries point to one IP. The output doesn't identify the physical servers or how DHCP reaches the client. |
| Link-local IPv6 address, no IPv6 default gateway shown | This snapshot doesn't establish routed IPv6 connectivity. |
| VMnet1 and VMnet8 up on distinct `/24` networks | VMnet1 overlaps my original management proposal. Neither adapter provides a physical Ethernet connection. |

### Two computers, two observations

I previously connected the **M90q** to campus Wi-Fi under Windows 11. The **ThinkPad** snapshot shows a residence connection profile. I haven't confirmed the active SSID and authentication method on each device at the same time. Even matching SSIDs wouldn't establish whether the two devices can reach each other.

I'll compare the following locally on each Windows machine, keeping network names and hardware identifiers out of Git.

```powershell
netsh wlan show interfaces
```

## Design constraints

- I have one unlabelled wall jack. Its activation and registration requirements are unknown.
- My ThinkPad dual-boots Windows 11 and Fedora. I don't have a wired adapter or dock for it yet.
- The residence prohibits wireless routers, personal access points, service redistribution and website hosting over its connection. I'll keep the lab offline while I clarify which private services are allowed.
- I'll keep the management interface and lab DHCP service off the residence network. Client isolation is still unknown.

## Test plan

### 1. Establish the wired baseline

Check the residence instructions for wired access. If permitted, use the M90q's built-in Ethernet port while Windows is still installed. Leave addressing automatic, temporarily disconnect Wi-Fi and connect the PC directly to the wall. This takes the laptop adapter out of the first test.

| Check | What I'll record |
| --- | --- |
| Physical link | Adapter detected, link up or down, negotiated speed if available |
| Access | Any sign-in or registration prompt and the approved next step |
| Addressing | Whether the adapter gained a usable address, default route and DNS configuration |
| Normal use | Whether a familiar website opens over Ethernet with Wi-Fi off |

A working browser session would establish internet access for the M90q. Reachability between my devices is a separate question. If a check fails, I'll record the last successful step before changing anything.

### 2. Test a private management link

Before assigning addresses, review the routes on each OS with the usual virtual networks active. Check for broader routes as well as exact matches.

**Windows PowerShell**

```powershell
Get-NetRoute -AddressFamily IPv4 |
    Sort-Object DestinationPrefix |
    Select-Object DestinationPrefix, InterfaceAlias, RouteMetric
```

**Fedora**

```bash
ip -4 route show table all
```

Choose a free private `/30` for the two endpoints. The four addresses cover the network, the ThinkPad, the M90q and the broadcast address. The final prefix is still undecided.

Disconnect the M90q from the wall and Wi-Fi. Connect it directly to the ThinkPad through a borrowed or purchased Ethernet adapter. Give each end a static address, leave gateway and DNS blank on the laptop's direct link and keep connection sharing off. Keep the lab bridge separate from the physical port.

Once Proxmox is installed, I'll run the same checks from each OS.

| Test | Windows 11 | Fedora |
| --- | --- | --- |
| Confirm the selected route uses the wired adapter | Pending | Pending |
| Reach the dashboard on the private link | Pending | Pending |
| Open a new SSH session | Pending | Pending |
| Reconnect after a host reboot | Pending | Pending |

If I lose access, I'll use the local monitor and keyboard to check the host address and bridge configuration.

### 3. Choose the uplink

The direct link occupies the server's Ethernet port. I'll keep it offline for the first VM experiment. Once I know the residence rules and wired results, I'll compare permitted ways to add internet access without depending on that connection for local management.

## What I'll publish

I'll share sanitized observations, diagrams of my lab and verified changes. Raw connection details, device identifiers, login prompts and residence network addresses stay out of Git. My DHCP server and packet captures stay on the isolated virtual bridge.
