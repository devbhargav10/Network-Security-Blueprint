# Cisco IOS XE Configuration Cookbook

> Lab-only illustrative templates. Platform, release, feature license and syntax vary. Use a console session, backup, change ticket, peer review and rollback plan. Replace documentation IPs and secrets before use.

## How to read every configuration
- **Intent:** what outcome is desired?
- **Prerequisites:** feature support, image/license, topology, addressing, AAA reachability.
- **Apply:** smallest safe change, preferably one feature at a time.
- **Verify:** inspect operational state and test traffic from both directions.
- **Failure injection:** deliberately break one dependency in a lab.
- **Rollback:** remove or restore only the changed configuration.

## VLAN, access port and trunk
```ios
vlan 10
 name USERS
vlan 20
 name SERVERS
vlan 99
 name NATIVE-UNUSED
interface GigabitEthernet1/0/10
 description USER-EDGE
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 spanning-tree bpduguard enable
interface GigabitEthernet1/0/48
 description UPLINK
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,99
```
**Why:** VLANs form Layer-2 broadcast domains; trunks carry multiple VLANs using tags. Native VLAN frames are untagged on common 802.1Q trunks, so both ends must agree. Allow only needed VLANs.
**Verify:** `show vlan brief`, `show interfaces trunk`, `show interfaces switchport`, `show mac address-table dynamic`.
**Break/fix:** remove VLAN 10 from allowed list; verify local access still works but remote VLAN path fails. Restore allowed list.

## LACP EtherChannel
```ios
interface range GigabitEthernet1/0/47-48
 channel-group 1 mode active
interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
```
Member links must match speed/duplex, trunk/access mode, allowed/native VLANs and compatible settings. LACP active/passive negotiates; passive/passive does not. Static `mode on` has no negotiation and can create dangerous mismatches.
**Verify:** `show etherchannel summary`, `show lacp neighbor`, `show interfaces port-channel 1`.

## Rapid STP and edge protection
```ios
spanning-tree mode rapid-pvst
spanning-tree vlan 10,20 root primary
spanning-tree portfast default
spanning-tree bpduguard default
```
STP elects a root bridge, chooses root/designated ports and blocks redundant paths to prevent loops. Root placement should be deliberate. PortFast is for edge ports only; BPDU Guard protects edge ports from unexpected switches.
**Verify:** `show spanning-tree vlan 10`, `show spanning-tree root`, `show errdisable recovery`.

## Port security (non-802.1X fallback)
```ios
interface GigabitEthernet1/0/10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
```
MAC-based controls are not strong identity: spoofing is possible. Prefer 802.1X for managed endpoints and carefully designed exceptions for printers/IoT.

## HSRP gateway redundancy
```ios
interface Vlan10
 ip address 10.10.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
```
Hosts use the virtual IP as default gateway. Track upstream reachability where supported; a router that is alive but disconnected upstream should not remain preferred. Preempt behavior and timers require design and testing.
**Verify:** `show standby brief`, `show standby vlan 10`.

## OSPFv2 with passive-interface default
```ios
router ospf 1
 router-id 10.255.255.1
 passive-interface default
 no passive-interface GigabitEthernet0/0/1
 network 10.0.0.0 0.255.255.255 area 0
```
OSPF forms neighbor relationships on enabled interfaces, exchanges LSAs, builds the LSDB and runs SPF. Passive interfaces advertise networks without sending Hellos. Choose router IDs, area boundaries and summarization intentionally. Authentication syntax/algorithm support varies by IOS XE release.
**Verify:** `show ip ospf neighbor`, `show ip ospf interface`, `show ip ospf database`, `show ip route ospf`.

## eBGP with outbound prefix filtering
```ios
ip prefix-list OUT seq 10 permit 198.51.100.0/24
router bgp 65001
 neighbor 203.0.113.1 remote-as 65002
 address-family ipv4
  network 198.51.100.0 mask 255.255.255.0
  neighbor 203.0.113.1 activate
  neighbor 203.0.113.1 prefix-list OUT out
```
BGP exchanges reachability, not a guarantee that a path is safe or optimal. Apply inbound/outbound policy, max-prefix safeguards, route validation where available and explicit community/local-preference strategy.
**Verify:** `show ip bgp summary`, `show ip bgp`, `show ip route bgp`, advertised/received route inspection.

## PAT / NAT overload
```ios
ip access-list standard NAT-INSIDE
 permit 10.10.0.0 0.0.255.255
interface Vlan10
 ip nat inside
interface GigabitEthernet0/0/0
 ip nat outside
ip nat inside source list NAT-INSIDE interface GigabitEthernet0/0/0 overload
```
NAT changes address/port tuples; it is not a substitute for firewall policy. Confirm return routing, ACLs, DNS, logging and application behavior.
**Verify:** `show ip nat translations`, `show ip nat statistics`.

## IKEv2/IPsec route-based VPN concepts
A production tunnel needs peer identity, proposals, authentication, key lifecycle, crypto policy, routing, MTU/MSS, NAT traversal, anti-replay and monitoring. Use current platform-specific Cisco configuration guides rather than copying generic syntax blindly. Never commit real PSKs or private keys.
**Verify:** `show crypto ikev2 sa`, `show crypto ipsec sa`, route table, counters and end-to-end application tests.

## TACACS+ device administration (illustrative)
```ios
aaa new-model
tacacs server ISE-T
 address ipv4 192.0.2.20
 key <SECRET>
aaa group server tacacs+ ISE-TAC
 server name ISE-T
aaa authentication login default group ISE-TAC local
aaa authorization exec default group ISE-TAC local
aaa authorization commands 15 default group ISE-TAC local
aaa accounting commands 15 default start-stop group ISE-TAC
```
Keep a tested local break-glass account and console session before enabling remote AAA. Test authentication, exec authorization, command authorization and accounting separately. Failure policy is a security/availability decision.

## Management plane baseline
```ios
ip ssh version 2
line vty 0 15
 transport input ssh
 exec-timeout 10 0
no ip http server
ntp server 192.0.2.10
logging host 192.0.2.40
```
Also use dedicated management reachability, ACLs, SNMPv3, secure secrets, config archive/backup, role-based access and monitored time synchronization. `service password-encryption` is weak obfuscation—not secure secret storage.

## RADIUS failure behavior
Decide per endpoint class: fail closed, restricted critical VLAN, or narrowly scoped fail-open. A critical-auth VLAN must not become unrestricted corporate access. Test server dead/alive detection, CoA, reauthentication and recovery behavior on the exact platform/release.

## TrustSec / SGT
Security Group Tags express identity-based group membership; policy matrices define permitted group-to-group communication. SGT propagation and enforcement are distinct: confirm where tags are assigned, transported (for example SXP or inline metadata), and enforced. Verify platform support and path consistency.

## Change/verification checklist
1. Save pre-change state and capture show outputs.
2. Confirm console/out-of-band access and rollback owner.
3. Apply minimal change; verify control plane and data plane separately.
4. Test permitted and denied flows, failover, logging and management access.
5. Capture evidence, update diagrams and document exceptions.
6. Roll back if success criteria fail; never leave a partial security policy undocumented.

## Official references
- Cisco IOS XE configuration guides: https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-xe/products-installation-and-configuration-guides-list.html
- Cisco command references: https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-xe/products-command-reference-list.html
- Cisco ISE admin guides: https://www.cisco.com/c/en/us/support/security/identity-services-engine/products-maintenance-guides-list.html
