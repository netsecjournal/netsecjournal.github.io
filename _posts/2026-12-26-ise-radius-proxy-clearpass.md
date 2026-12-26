---
title: Using Cisco ISE as a RADIUS proxy to Aruba ClearPass
summary: The switch only knows ISE, and ClearPass checks the user. I tested two ways to hand out the VLAN and SGT.
topic: NAC
date: 2026-12-26 12:00:00 +0700
---

Can a Cisco switch keep talking only to ISE while ClearPass makes the identity decision? In my lab it can. ISE forwards each 802.1X request to ClearPass, and the answer comes back through ISE to the switch.

I tested two designs:

- **Option 1, pass-through:** ClearPass sends the VLAN and SGT. ISE forwards them unchanged.
- **Option 2, authorization on ISE:** ClearPass checks the user and returns a group label. ISE turns the label into a VLAN and SGT.

## Lab setup

<figure>
<svg class="topo" viewBox="0 0 640 150" role="img" aria-label="Supplicant connects to the switch with 802.1X. The switch sends RADIUS to ISE, and ISE proxies it to ClearPass." fill="none" stroke="currentColor" stroke-width="2">
<path d="M120 75h50M290 75h50M460 75h50"/>
<rect x="10" y="45" width="110" height="60" rx="4"/><rect x="170" y="45" width="120" height="60" rx="4"/><rect class="hot" x="340" y="45" width="120" height="60" rx="4"/><rect x="510" y="45" width="120" height="60" rx="4"/>
<g stroke="none" fill="currentColor" text-anchor="middle" font-size="16" font-weight="600"><text x="65" y="81">Supplicant</text><text x="230" y="81">Switch</text><text class="on" x="400" y="81">ISE</text><text x="570" y="81">ClearPass</text></g>
<g stroke="none" fill="currentColor" text-anchor="middle" font-size="13"><text x="145" y="30">802.1X</text><text x="315" y="30">RADIUS</text><text x="485" y="30">RADIUS proxy</text></g>
</svg>
<figcaption>The switch never talks to ClearPass directly.</figcaption>
</figure>

The switch and the supplicant are both IOSvL2 nodes in PNETLab. ClearPass is version 6.11.0. The addresses below are examples, not the ones from my lab.

| Device | Example address |
|---|---|
| Switch | 192.0.2.10 |
| Cisco ISE | 192.0.2.20 |
| ClearPass | 192.0.2.30 |

## Switch configuration

ISE is the only RADIUS server on the switch.

```
aaa new-model
radius server ISE
 address ipv4 192.0.2.20 auth-port 1812 acct-port 1813
 key <SHARED_SECRET>
aaa group server radius ISE-GRP
 server name ISE
ip radius source-interface GigabitEthernet0/0
aaa authentication dot1x default group ISE-GRP
aaa authorization network default group ISE-GRP
aaa accounting dot1x default start-stop group ISE-GRP
radius-server vsa send authentication
radius-server vsa send accounting
dot1x system-auth-control
!
vlan 20
 name EMPLOYEE
vlan 30
 name CONTRACTOR
!
interface GigabitEthernet1/0
 switchport mode access
 authentication port-control auto
 dot1x pae authenticator
 dot1x timeout tx-period 10
```

The second IOSvL2 node plays the client:

```
dot1x system-auth-control
dot1x credentials LAB
 username user
 password <PASSWORD>
!
interface GigabitEthernet0/0
 switchport mode access
 dot1x pae supplicant
 dot1x credentials LAB
```

In this lab the IOSvL2 supplicant used EAP-MD5. That is enough to test the flow, but it isn't a method for real users.

## ISE: forward everything to ClearPass

Both options need these four objects:

1. **Network device:** the switch, 192.0.2.10.
2. **External RADIUS server:** ClearPass, 192.0.2.30, ports 1812 and 1813.
3. **RADIUS server sequence:** `PROXY_CPPM`, containing ClearPass, with remote accounting on.
4. **Policy set:** `PROXY_TO_CPPM`, placed above Default. The condition is Network Access Protocol equals RADIUS, and it uses the sequence instead of an allowed protocols list.

## ClearPass: accept requests from ISE

Add ISE as a network device. The switch doesn't need to be added, because the packets come from ISE.

Then create an 802.1X Wired service with EAP-MD5 allowed and the local user database as its source. I used two local users: `user` with the Employee role, and `contractor` with the Contractor role.

**The service rule was the part that caught me out.** For a proxied request, `Connection:NAD-IP-Address` holds the address of the switch, not of ISE. My rule matches either address.

## Option 1: ClearPass sends the VLAN and SGT

The enforcement profile for employees returns:

| Attribute | Value |
|---|---|
| Tunnel-Type | VLAN |
| Tunnel-Medium-Type | 802 |
| Tunnel-Private-Group-Id | 20 |
| Cisco-AVPair | `cts:security-group-tag=0004-00` |

In ISE's default list, SGT 4 is Employees and SGT 5 is Contractors. On ISE, leave "continue to Authorization Policy" off so the reply passes through untouched.

## Option 2: ISE decides from a group label

ClearPass now returns only a label, such as `group=EMPLOYEE`, in a Cisco-AVPair. It sends no VLAN and no SGT.

On ISE, open the server sequence's Advanced Attribute Settings and turn on "On Access-Accept, continue to Authorization Policy". Then add the rules:

| If cisco-av-pair equals | VLAN | SGT |
|---|---|---|
| `group=EMPLOYEE` | 20 | Employees |
| `group=CONTRACTOR` | 30 | Contractors |
| anything else | Deny | None |

## Results

| Test | Option 1 | Option 2 |
|---|---|---|
| `user` | Authorized, VLAN 20 | Authorized, VLAN 20 |
| `contractor` | Rejected, no rule for the role | Authorized, VLAN 30 |

The contractor rejection in option 1 was expected, because I had only written a rule for employees.

I confirmed the SGT in the ISE live log for option 1. For option 2 the ISE rule assigns it, but I didn't check the value in the log. I couldn't check it on the switch in either case, because IOSvL2 doesn't support TrustSec (CTS).

## Problems I hit

**ISE error 11118, Message-Authenticator missing.** ClearPass didn't include that attribute in its reply. I turned off "Message Authenticator Required" for the ClearPass server in ISE. That is a lab workaround: the check helps protect against forged RADIUS replies, such as the Blast-RADIUS attack, so keep it on in production and fix the sending side.

**ClearPass rejected the request with no matching service.** This was the NAD-IP-Address issue above.

**An employee showed up as a contractor.** I had sent `0005-00` instead of `0004-00`.

**`Radius:Class` wasn't available as an ISE condition.** I sent the label in a Cisco-AVPair instead.

**"No sessions match" after clearing the session.** The supplicant had stopped sending EAPOL. Shutting and reopening its port started a new authentication.

**ISE showed the identity as "USERNAME".** ISE hides the username on failed attempts. The real reason was in ClearPass Access Tracker.

## Which one I would pick

Option 1 has fewer moving parts on ISE, but ClearPass has to know Cisco VLANs and tags. Option 2 keeps identity in ClearPass and network policy in ISE, so I'd choose it when the two are managed separately.

Still untested: Active Directory groups through ClearPass, pxGrid to a firewall, TrustSec enforcement, and Change of Authorization through the proxy.
