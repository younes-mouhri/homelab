# Residence network assessment

[Homelab](../README.md) · [Lab journal](../journal/README.md)

**Question** · Can I manage the M90q from either OS on my ThinkPad, even when the residence connection is unavailable?

## What I know so far

| Item | Evidence | Still open |
| --- | --- | --- |
| Residence Ethernet | There's a wall jack in my room. | Link, device registration, authentication and IP configuration |
| Wi-Fi | The M90q recorded Wi-Fi traffic under Windows. | Which connection was in use and whether my own devices can communicate on residence Wi-Fi |
| Server | One onboard Ethernet port and Wi-Fi. | Which connection, if any, I'll use for the lab's internet access |
| Laptop | X1 Carbon Gen 14 dual-booting Windows 11 and Fedora. | Availability of an Ethernet adapter or dock and operation under both systems |
| Upstream network | Residence IT manages it. | Rules for personal servers, routers and sharing a connection |

I haven't established whether the residence isolates clients or filters traffic between my devices. I'll only test my own equipment within the residence rules. The shared network stays outside the lab.

## Test plan

### 1. Establish the wired baseline

Check the residence connection instructions first. With an approved laptop connection, plug the ThinkPad into the wall using an Ethernet adapter or dock. Keep automatic addressing enabled. Temporarily turn off Wi-Fi so a working wireless connection can't mask a failed wired test.

| Check | What I'll record |
| --- | --- |
| Physical link | Adapter detected, link up or down, negotiated speed if available |
| Access | Any sign-in or registration prompt and the approved next step |
| Addressing | Whether the adapter gained a usable address, default route and DNS configuration |
| Normal use | Whether a familiar website opens over Ethernet with Wi-Fi off |

A working browser session would establish internet access for that laptop. Reachability between my devices is a separate question. If a check fails, I'll record the last successful step before changing anything.

### 2. Test a private management link

Disconnect the wall cable. Connect the ThinkPad directly to the Tiny. Pick an unused private subnet that doesn't overlap my other connections. Give each end a static address on that subnet and leave the laptop's gateway and DNS fields empty for this link. Keep connection sharing off.

Once Proxmox is installed, I'll run the same checks from each OS.

| Test | Windows 11 | Fedora |
| --- | --- | --- |
| Reach the dashboard on the private link | Pending | Pending |
| Open a new SSH session | Pending | Pending |
| Reconnect after a host reboot | Pending | Pending |

If I lose access, I'll use the local monitor and keyboard to check the host address and bridge configuration.

### 3. Choose the uplink

The direct link occupies the server's Ethernet port. I'll keep it offline for the first VM experiment. Once I know the residence rules and wired results, I'll compare permitted ways to add internet access without depending on that connection for local management.

## What I'll publish

I'll share sanitized observations, diagrams of my lab and verified changes. Raw connection details, device identifiers, login prompts and residence network addresses stay out of Git. My DHCP server and packet captures stay on the isolated virtual bridge.
