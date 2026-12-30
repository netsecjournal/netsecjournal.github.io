---
title: Using Cisco ISE as a RADIUS proxy to Aruba ClearPass
summary: The switch only knows ISE, and ClearPass checks the identity. I tested 802.1X with two ways to hand out the VLAN and SGT, then added MAB for printers.
topic: NAC
image: /images/preview/ise-radius-proxy-clearpass.png
image_alt: "Using Cisco ISE as a RADIUS proxy to Aruba ClearPass. Diagram: switch to Cisco ISE to ClearPass."
date: 2026-12-26 12:00:00 +0700
---

Can a Cisco switch keep talking only to ISE while ClearPass makes the identity decision? In my lab it can. ISE forwards each 802.1X request to ClearPass, and the answer comes back through ISE to the switch.

I tested two designs:

- **Option 1, pass-through:** ClearPass sends the VLAN and SGT. ISE forwards them unchanged.
- **Option 2, authorization on ISE:** ClearPass checks the user and returns a group label. ISE turns the label into a VLAN and SGT.

I then added MAC authentication to option 2, for devices that can't do 802.1X.

*Updated 30 December 2026: added the [MAB section](#adding-mab-for-devices-without-8021x) and corrected the ClearPass service rule.*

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

<figure>
<a href="/images/ise-policy-set.png"><img class="wide" src="/images/ise-policy-set.png" alt="ISE policy sets with PROXY_TO_CPPM above Default, using the server sequence PROXY_CPPM"></a>
<figcaption>The policy set sits above Default and points to the server sequence.</figcaption>
</figure>

## ClearPass: accept requests from ISE

Add ISE as a network device. The switch doesn't need to be added, because the packets come from ISE.

Then create an 802.1X Wired service with EAP-MD5 allowed and the local user database as its source. I used two local users: `user` with the Employee role, and `contractor` with the Contractor role.

**The service rule was the part that caught me out.** For a proxied request, `Connection:NAD-IP-Address` holds the address of the switch, not of ISE. So the rule matches `Connection:Src-IP-Address`, the address the packet really came from. That is always ISE, and new switches only have to be added there.

<figure>
<a href="/images/clearpass-service-rule.png"><img class="wide" src="/images/clearpass-service-rule.png" alt="ClearPass service rule matching Src-IP-Address equals the ISE address"></a>
<figcaption>One condition: the source address is ISE. I covered the real value with a label.</figcaption>
</figure>

## Option 1: ClearPass sends the VLAN and SGT

The enforcement profile for employees returns:

| Attribute | Value |
|---|---|
| Tunnel-Type | VLAN |
| Tunnel-Medium-Type | 802 |
| Tunnel-Private-Group-Id | 20 |
| Cisco-AVPair | `cts:security-group-tag=0004-00` |

In ISE's default list, SGT 4 is Employees and SGT 5 is Contractors. On ISE, leave "continue to Authorization Policy" off so the reply passes through untouched.

<figure>
<a href="/images/ise-result-option-1.png"><img src="/images/ise-result-option-1.png" alt="ISE live log result showing VLAN 20 and cts:security-group-tag=0004-00"></a>
<figcaption>The ISE live log for option 1: VLAN 20 and the SGT, exactly as ClearPass sent them.</figcaption>
</figure>

## Option 2: ISE decides from a group label

ClearPass now returns only a label, such as `group=EMPLOYEE`, in a Cisco-AVPair. It sends no VLAN and no SGT.

On ISE, open the server sequence's Advanced Attribute Settings and turn on "On Access-Accept, continue to Authorization Policy".

<figure>
<a href="/images/ise-continue-to-authorization.png"><img src="/images/ise-continue-to-authorization.png" alt="ISE option On Access-Accept, continue to Authorization Policy, ticked"></a>
<figcaption>This checkbox is the main difference between the two options on ISE.</figcaption>
</figure>

Then add the rules:

| If cisco-av-pair equals | VLAN | SGT |
|---|---|---|
| `group=EMPLOYEE` | 20 | Employees |
| `group=CONTRACTOR` | 30 | Contractors |
| anything else | Deny | None |

<figure>
<a href="/images/ise-authorization-rules.png"><img class="wide" src="/images/ise-authorization-rules.png" alt="ISE authorization policy with rules CLASS-EMPLOYEE, CLASS-CONTRACTOR and Default"></a>
<figcaption>The rules in ISE. The hit counts were still zero when I took this screenshot.</figcaption>
</figure>

## 802.1X results

| Test | Option 1 | Option 2 |
|---|---|---|
| `user` | Authorized, VLAN 20 | Authorized, VLAN 20 |
| `contractor` | Rejected, no rule for the role | Authorized, VLAN 30 |

<figure>
<a href="/images/clearpass-access-tracker.png"><img class="wide" src="/images/clearpass-access-tracker.png" alt="ClearPass Access Tracker listing accepted requests for user and rejected requests for contractor"></a>
<figcaption>Option 1 in ClearPass Access Tracker: user accepted, contractor rejected.</figcaption>
</figure>

<figure>
<a href="/images/switch-user-vlan-20.png"><img src="/images/switch-user-vlan-20.png" alt="Switch output showing user authorized with VLAN 20"></a>
<figcaption>Option 1 on the switch: user is authorized in VLAN 20.</figcaption>
</figure>

<figure>
<a href="/images/ise-live-log-option-2.png"><img class="wide" src="/images/ise-live-log-option-2.png" alt="ISE live log showing AUTHZ-CONTRACTOR and AUTHZ-EMPLOYEE-VLAN20 profiles"></a>
<figcaption>Option 2 in the ISE live log: the top three rows now show an authorization profile.</figcaption>
</figure>

<figure>
<a href="/images/switch-contractor-vlan-30.png"><img src="/images/switch-contractor-vlan-30.png" alt="Switch output showing contractor authorized with VLAN 30"></a>
<figcaption>Option 2 on the switch: contractor is authorized in VLAN 30.</figcaption>
</figure>

The contractor rejection in option 1 was expected, because I had only written a rule for employees.

I confirmed the SGT in the ISE live log for option 1. For option 2 the ISE rule assigns it, but I didn't check the value in the log. I couldn't check it on the switch in either case, because IOSvL2 doesn't support TrustSec (CTS).

## Adding MAB for devices without 802.1X

Printers and cameras usually can't log in with 802.1X, so the switch has to use their MAC address instead. This is MAC Authentication Bypass, or MAB. The request takes the same path through ISE to ClearPass. Only the identity changes, from a username to a MAC address.

1. The switch sends the MAC address to ISE as the RADIUS username.
2. ISE forwards the request to ClearPass, using the policy set and server sequence I already had.
3. ClearPass looks up the MAC. A known printer gets `group=PRINTER`. An unknown MAC is rejected.
4. ISE matches `group=PRINTER` and sends VLAN `PRINTER` to the switch.

I don't have a printer in the lab, so the IOSvL2 client node plays that part.

### Switch

I added VLAN 40 and turned on `mab` next to 802.1X on the same port:

```
vlan 40
 name PRINTER
!
interface GigabitEthernet1/0
 switchport mode access
 authentication event fail action next-method
 authentication host-mode multi-auth
 authentication order dot1x mab
 authentication priority dot1x mab
 authentication port-control auto
 mab
 dot1x pae authenticator
 dot1x timeout tx-period 10
```

With this order the switch tries 802.1X first and falls back to MAB, so PCs and printers can share one port configuration.

### ClearPass

**Endpoint.** I registered the client's MAC address, set its status to Known, and gave it the attribute Device Type = Printer.

**Policy.** One rule: if the endpoint's Device Type equals Printer, send the profile below. The default is Deny Access.

| Attribute | Value |
|---|---|
| Class | PRINTER |
| Cisco-AVPair | `group=PRINTER` |

**Service.** The type is MAC Authentication, with the method [MAC AUTH] and the Endpoints Repository as the source. The rule needs only two conditions:

- **Client-Mac-Address equals the RADIUS username.** This is what marks a request as MAB. With 802.1X the username is a person's name.
- **Src-IP-Address equals the ISE address.** The request came through the proxy.

<figure>
<a href="/images/clearpass-mab-service-rule.png"><img class="wide" src="/images/clearpass-mab-service-rule.png" alt="ClearPass MAB service rule with two conditions, Client-Mac-Address equals the RADIUS username and Src-IP-Address equals the ISE address"></a>
<figcaption>The MAB service rule. I covered the real address with a label.</figcaption>
</figure>

The MAC Authentication template also adds conditions on NAS-Port-Type and Service-Type. I removed both, ran the tests again, and got the same results.

**Service order matters.** ClearPass uses the first service that matches. My 802.1X service accepts anything that comes from ISE, so the MAB service has to sit above it.

<figure>
<a href="/images/clearpass-service-order.png"><img class="wide" src="/images/clearpass-service-order.png" alt="ClearPass service list with the MAB service in position 7 and the 802.1X service in position 8"></a>
<figcaption>MAB at 7, 802.1X at 8.</figcaption>
</figure>

### ISE

The policy set and the server sequence didn't change. I added one authorization rule and one profile:

| If cisco-av-pair equals | Profile | VLAN sent |
|---|---|---|
| `group=PRINTER` | AUTHZ-PRINTER-VLANNAME | `PRINTER` |

This profile sends the VLAN by name, not by number. The name has to match the VLAN name on the switch exactly.

<figure>
<a href="/images/ise-mab-rules.png"><img class="wide" src="/images/ise-mab-rules.png" alt="ISE authorization policy with rules CLASS-EMPLOYEE, CLASS-PRINTER and CLASS-CONTRACTOR"></a>
<figcaption>CLASS-PRINTER next to the two user rules. The Default rule below them denies everything else.</figcaption>
</figure>

### MAB results

| Test | ClearPass | Switch |
|---|---|---|
| Known MAC | Accepted by the MAB service | Authorized with mab, VLAN 40 |
| Same MAC, set to Unknown | Rejected by the MAB service | mab stopped, port moved on to 802.1X |
| `contractor` with 802.1X | Accepted by the 802.1X service | Authorized with dot1x, VLAN 30 |

<figure>
<a href="/images/clearpass-mab-tracker.png"><img class="wide" src="/images/clearpass-mab-tracker.png" alt="ClearPass Access Tracker with one accepted and one rejected MAB request, and two accepted 802.1X requests for contractor"></a>
<figcaption>Access Tracker, newest first. Each request landed in the right service.</figcaption>
</figure>

<figure>
<a href="/images/switch-mab-vlan-40.png"><img src="/images/switch-mab-vlan-40.png" alt="Switch output showing the client authorized by mab in VLAN 40, with its MAC address as the username"></a>
<figcaption>Known MAC: the username is the MAC address, and the port is in VLAN 40.</figcaption>
</figure>

<figure>
<a href="/images/switch-mab-rejected.png"><img src="/images/switch-mab-rejected.png" alt="Switch output showing mab stopped and dot1x successful for contractor in VLAN 30"></a>
<figcaption>Unknown MAC: mab stopped, then contractor logged in with 802.1X and got VLAN 30.</figcaption>
</figure>

### Limits of the MAB test

IOSvL2 didn't start MAB from ordinary traffic. To trigger it I switched the port to `mab dot1x` for the tests and let the client send EAPOL. I put the order back to `dot1x mab` afterwards. I haven't repeated this on a physical switch with a real printer.

A MAC address is easy to copy, so MAB proves less than 802.1X. Give those devices their own VLAN and limit what it can reach.

## Problems I hit

**ISE error 11118, Message-Authenticator missing.** ClearPass didn't include that attribute in its reply. I turned off "Message Authenticator Required" for the ClearPass server in ISE. That is a lab workaround: the check helps protect against forged RADIUS replies, such as the Blast-RADIUS attack, so keep it on in production and fix the sending side.

**ClearPass rejected the request with no matching service.** My first rule looked for the ISE address in NAD-IP-Address. Matching on Src-IP-Address fixed it.

**An employee showed up as a contractor.** I had sent `0005-00` instead of `0004-00`.

**`Radius:Class` wasn't available as an ISE condition.** I sent the label in a Cisco-AVPair instead.

**"No sessions match" after clearing the session.** The supplicant had stopped sending EAPOL. Shutting and reopening its port started a new authentication.

**ISE showed the identity as "USERNAME".** ISE hides the username on failed attempts. The real reason was in ClearPass Access Tracker.

## Where to look when it fails

Two logs tell you how far a request got: ISE Live Logs and ClearPass Access Tracker.

- **Nothing in ISE:** the problem is between the switch and ISE. Check the network device entry and the shared secret.
- **In ISE, but not in Access Tracker:** the problem is between ISE and ClearPass. The ISE log details show whether the request was forwarded and whether a reply came back. ClearPass Event Viewer shows requests from unknown devices.
- **Rejected in Access Tracker:** check which service it matched, then the endpoint status.
- **Accepted in both, but the wrong VLAN:** compare the VLAN name in the ISE profile with the one on the switch.

## Which one I would pick

Option 1 has fewer moving parts on ISE, but ClearPass has to know Cisco VLANs and tags. Option 2 keeps identity in ClearPass and network policy in ISE, so I'd choose it when the two are managed separately.

Still untested: Active Directory groups through ClearPass, pxGrid to a firewall, TrustSec enforcement, and Change of Authorization through the proxy.
