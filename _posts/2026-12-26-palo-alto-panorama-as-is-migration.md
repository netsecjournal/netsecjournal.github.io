---
title: Migrating a Palo Alto firewall as-is into existing Panorama templates
summary: New hardware, same design. The steps I followed, and the seven problems I hit on the way.
topic: Firewall
image: /images/preview/palo-alto-panorama-as-is-migration.png
image_alt: "Migrating a Palo Alto firewall as-is into existing Panorama templates. Diagram: old firewall to new firewall, managed by Panorama."
date: 2026-12-26 18:50:00 +0700
---

Can you replace an old Palo Alto firewall with a newer model and keep the Panorama templates and device groups you already have? Yes. I did it as an as-is migration: new hardware, same design, same policy.

The problems came from small details, and one of them looked fine in Panorama. This post covers the steps I followed and the seven problems I hit.

This comes from project work, not a lab, so I'm not showing any real configuration. All names and addresses below are examples.

## How the pieces fit together

| Panorama object | What it holds | Example |
|---|---|---|
| Template | Interfaces, zones, virtual routers, device settings | `TPL-BASE` |
| Template stack | Several templates combined for one site | `TS-SITE-A` |
| Device group | Policies, objects, security profiles | `DG-SITE-A` |

Each site has its own template stack, but the stacks can share a base template. On a firewall with several virtual systems (vsys), each vsys gets its own device group, because each one has its own policy.

<figure>
<svg class="topo" viewBox="0 0 640 210" role="img" aria-label="Panorama pushes the device group first and the template stack second to the new firewall. A zone in the template refers to a log forwarding profile in the device group." fill="none" stroke="currentColor" stroke-width="2">
<path d="M130 90L190 50M130 120L190 160M450 50L510 90M450 160L510 120"/><path d="M320 130V82" stroke-dasharray="5 5"/><path d="M314 90l6-10 6 10"/>
<rect x="10" y="75" width="120" height="60" rx="4"/><rect x="190" y="20" width="260" height="60" rx="4"/><rect x="190" y="130" width="260" height="60" rx="4"/><rect class="hot" x="510" y="75" width="120" height="60" rx="4"/>
<g stroke="none" fill="currentColor" text-anchor="middle" font-size="16" font-weight="600"><text x="70" y="111">Panorama</text><text x="320" y="46">1. Device group</text><text x="320" y="156">2. Template stack</text><text class="on" x="570" y="111">Firewall</text></g>
<g stroke="none" fill="currentColor" text-anchor="middle" font-size="13"><text x="320" y="67">log forwarding profile</text><text x="320" y="177">zone</text><text x="362" y="110">refers to</text></g>
</svg>
<figcaption>The zone needs a profile from the device group, so the push order matters.</figcaption>
</figure>

## Migration steps

1. **Upgrade Panorama first,** so it supports the PAN-OS version on the new firewalls.
1. **Stage the new firewall.** Upgrade PAN-OS, activate the licenses, and set a temporary management IP.
2. **Configure HA locally.** I set the HA links and priority on each firewall, not in Panorama.
3. **Create the vsys locally,** if the firewall uses more than one.
4. **Connect it to Panorama.** Add the new serial number in Panorama, then set the Panorama address on the firewall.
5. **Add the serial number** to the existing template stack and device group.
6. **Push the device group first,** then the template stack.
7. **Check the result on the firewall.** Don't rely on the sync status alone.
8. **Cut over in a maintenance window.** Disable the switch ports to the old firewall and enable the ports to the new one, or move the cables.
9. **Test,** then hand over the documentation.

## Problems I hit

### 1. The push failed because the vsys didn't match

The vsys on the new firewall didn't have the name that the template expected. Panorama pushes are [matched by vsys name first](https://knowledgebase.paloaltonetworks.com/kCSArticleDetail?id=kA10g000000ClJy), before the vsys ID is considered.

**Fix:** create the vsys on the firewall with exactly the same display name, then push again.

### 2. The template push failed on a missing object

A zone in the template used a log forwarding profile. That profile lives in Shared or in a device group, and the new firewall didn't have it yet.

**Fix:** I pushed the device group first, then the template stack. Palo Alto's [article on this error](https://knowledgebase.paloaltonetworks.com/KCSArticleDetail?id=kA10g000000Clpw) describes another way: push the device group with "Include Device and Network Templates" enabled, so both go together.

### 3. Panorama said "In Sync", but some rules were missing

This is the one I'd check first next time. Some rules had a [Target](https://docs.paloaltonetworks.com/panorama/11-1/panorama-admin/manage-firewalls/manage-device-groups/push-a-policy-rule-to-a-subset-of-firewalls) set to the old firewall. Panorama was doing what the rules said, so it showed no error.

**Fix:** set the target to any, or add the new firewall to it, then push again. Setting it to any installs the rule on every firewall in the device group, so check that this is what you want.

### 4. HA sync didn't copy the Panorama configuration

"Sync to peer" only copies local configuration. Configuration pushed from Panorama [isn't synchronized between the firewalls](https://docs.paloaltonetworks.com/pan-os/11-0/pan-os-admin/high-availability/reference-ha-synchronization).

**Fix:** push from Panorama to both HA peers.

### 5. VPN users connected but couldn't reach anything

The VPN address pool was in the same subnet as a firewall interface, so the firewall answered ARP for the VPN clients. The new firewall had a different MAC address, but the switch still remembered the old one. Traffic worked in one direction only.

**Fix:** clear the ARP entries for that subnet on the switch. A separate subnet for the VPN pool avoids the problem.

### 6. A public IP wasn't reachable from the internet

The cause was similar. The upstream device still had the old firewall's MAC address.

**Fix:** I shut and reopened the switch ports next to the firewall.

PAN-OS can also [send a gratuitous ARP](https://knowledgebase.paloaltonetworks.com/kCSArticleDetail?id=kA10g000000Clu9) to update its neighbours. I haven't tried this in a cutover yet:

```
test arp gratuitous ip 192.0.2.1 interface ethernet1/1
```

### 7. Ping worked, but it tested the wrong path

Without a source address, `ping` on PAN-OS leaves from the [management interface](https://docs.paloaltonetworks.com/ngfw/pan-os-cli-quick-start/cli-cheat-sheet-networking). A good reply says nothing about the path your users take.

**Fix:** always set the source to an address on a dataplane interface.

```
ping source 192.0.2.1 host 192.0.2.10
```

## Cutover checklist

**Before**

- PAN-OS version, licenses, and dynamic updates are correct.
- Panorama is already upgraded and [supports the firewall version](https://docs.paloaltonetworks.com/pan-os/11-1/pan-os-upgrade/upgrade-panorama/deploy-updates-to-firewalls-log-collectors-and-wildfire-appliances-using-panorama/panorama-log-collector-firewall-and-wildfire-version-compatibility).
- HA is healthy and the configuration is synchronized.
- The firewall is Connected and In Sync in Panorama.
- The number of rules on the firewall matches what you expect.
- No rule still targets only the old firewall.
- Someone is ready to clear ARP on the switches and upstream.

**After**

- Interfaces are up and the routing table is correct.
- Sessions, traffic logs, and threat logs look normal.
- VPN tunnels are up, and remote users can reach their resources.
- User-ID mappings appear.
- HA failover works.

These commands cover the first checks:

```
show panorama-status
show high-availability state
show routing route
```

**Rollback:** leave the old firewall in place. If the cutover fails, disable the ports to the new firewall and enable the old ones again. This was my plan, and I don't have a test result to share for it. Expect the same ARP problem on the way back.

## What I would do differently

I'd check three things before the maintenance window: the vsys names, the rule targets, and who can clear ARP on each side. "In Sync" tells you the push finished. It doesn't tell you that every rule reached the new firewall.
