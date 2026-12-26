# CCNA Study Guide — Network Foundations to Small Enterprise

## 1. Network fundamentals

### Network roles and models
A network connects endpoints and services through media, switching, routing, and policy controls. Know the purpose and limits of:
- End hosts, servers, NICs, access points, switches, routers, firewalls, controllers, and network management systems
- Client/server, peer-to-peer, cloud, on-premises, and hybrid service models
- OSI reference model and TCP/IP model as troubleshooting frameworks
- Control plane (protocols and decisions), data plane (packet forwarding), and management plane (configuration and operations)

**Encapsulation:** application data is carried by transport segments/datagrams, IP packets, and link-layer frames. Each hop normally rewrites link-layer framing while the IP packet is routed, except where NAT or other transformations apply.

### Common protocols and ports
| Protocol | Purpose | Common port or behavior |
|---|---|---|
| DNS | Name resolution | UDP/TCP 53 |
| DHCPv4 | Address configuration | UDP 67 server / 68 client |
| HTTP / HTTPS | Web application | TCP 80 / 443; modern HTTP/3 uses QUIC |
| SSH | Secure remote CLI | TCP 22 |
| Telnet | Legacy cleartext CLI | TCP 23; avoid for secure management |
| SMTP | Mail transfer | TCP 25; submission commonly 587 |
| NTP | Time synchronization | UDP 123 |
| SNMP | Monitoring/management | UDP 161 queries, 162 traps |
| RADIUS | AAA transport | Commonly UDP 1812 auth, 1813 accounting |
| TACACS+ | Device administration AAA | TCP 49 |
| Syslog | Event transport | Commonly UDP 514; secure/alternate transports exist |
| ICMP | IP diagnostics/errors | No TCP/UDP port |

Ports are conventional, not proof that a service is present or safe. Validate actual configuration.

## 2. Ethernet and switching

### MAC learning and forwarding
A switch learns source MAC addresses against ingress ports and VLAN context. It forwards known unicast traffic toward the learned port, floods eligible unknown unicast/broadcast within the VLAN, and filters traffic according to forwarding and security rules.

### VLANs and trunks
- VLANs define Layer 2 broadcast domains.
- Access ports commonly carry one data VLAN; trunks carry multiple VLANs using tagging.
- Native VLAN behavior and allowed VLAN lists must match both ends.
- VLANs alone are not a complete security boundary; use routed policy, ACLs, firewalls, or other segmentation controls where needed.
- Inter-VLAN routing requires a Layer 3 gateway and explicit policy.

### STP concepts
Spanning Tree prevents Layer 2 loops by selecting a loop-free topology. Understand root bridge election, root/designated/alternate roles, path cost, convergence, PortFast/edge behavior, BPDU Guard, Root Guard, Loop Guard, and UDLD where supported.

**Design practices:** control root placement, protect edge ports, document trunks, restrict allowed VLANs, and monitor topology changes. Do not enable edge-port behavior on links to switches.

### EtherChannel
Bundles compatible links into one logical connection for bandwidth and redundancy. Understand LACP negotiation, member consistency, load-sharing hashing, minimum links, and the difference between physical member status and logical port-channel state.

## 3. IPv4 and IPv6 addressing

### IPv4 subnetting
For a prefix /p, host bits are 32-p. Conventional subnet host count for ordinary IPv4 subnets is 2^(host bits)-2, with exceptions such as /31 point-to-point and /32 host routes. Plan subnets by site, role, summarization, growth, and broadcast-domain size.

Examples:
- 192.168.10.0/24: 256 addresses, normally 254 assignable host addresses.
- 192.168.10.0/26: 64 addresses, normally 62 assignable host addresses.
- 10.20.0.0/16 can be subdivided into smaller site/role networks; avoid arbitrary oversized flat segments.

### IPv6 essentials
Know global unicast, link-local, unique-local, multicast, anycast, solicited-node multicast, SLAAC, DHCPv6, Router Advertisement, Neighbor Discovery, and dual-stack operation. IPv6 has no broadcast. Security policy and monitoring must cover IPv6, not only IPv4.

## 4. Routing and IP connectivity

### Routing table
A route contains a prefix, next hop or exit interface, source/protocol, metric, and administrative preference where applicable. Longest-prefix match selects the most specific destination prefix; routing protocol preference and metrics select among candidate routes to the same prefix.

### Static and dynamic routing
- Static routes: simple, predictable, but require manual lifecycle or automation.
- Default route: sends unmatched destinations toward a chosen gateway.
- OSPF: link-state IGP; understand neighbors, areas, LSAs at conceptual level, cost, DR/BDR on broadcast networks, passive interfaces, and route filtering/summarization.
- BGP: path-vector interdomain and policy routing; CCNA-level familiarity with purpose and basic concepts, deeper enterprise/ISP design in advanced study.
- First-hop redundancy: virtual gateway concepts, active/standby behavior, failover and tracking.

### Troubleshooting
Check interface state, address/mask, ARP/ND, connected routes, next-hop reachability, route selection, ACLs, return path, and MTU. A ping failure alone does not prove an application is down; ICMP may be filtered.

## 5. IP services

### DHCP
Understand discover/offer/request/ack, scopes, exclusions, reservations, lease renewal, relay/helper behavior, and rogue DHCP risk. When clients cross subnets, a relay forwards the client broadcast to a server and inserts appropriate relay information.

### DNS
Understand recursive resolver, authoritative server, records A/AAAA/CNAME/MX/TXT/SRV/PTR, caching, TTL, split-horizon behavior, and DNS security policy. Troubleshoot name resolution separately from routing and application health.

### NAT and PAT
NAT translates addresses; PAT multiplexes sessions using transport identifiers. Understand inside/outside terminology, static translations, overload, order of operations, and how translation affects logging and troubleshooting. NAT is not a substitute for a firewall policy.

### NTP, SNMP, syslog, and QoS
- NTP supports consistent event timelines and certificate-related operations.
- SNMPv3 offers authentication/privacy options; use secure management and least privilege.
- Syslog centralizes event collection; define severity, timestamps, facility, transport, and retention.
- QoS classifies, marks, queues, shapes, and polices traffic; it cannot create bandwidth and should be tied to business requirements.

## 6. Wireless foundations

- 802.11 bands/channels, channel width, interference, signal-to-noise, roaming, AP/controller/cloud management, SSID, BSSID, RF design, and client behavior
- WPA2/WPA3, personal versus enterprise authentication, 802.1X/EAP and RADIUS integration
- Guest isolation, BYOD onboarding, certificate trust, and wireless access policy
- Diagnose RF, association, authentication, DHCP, DNS, and application stages separately

## 7. Security fundamentals

- AAA: authentication, authorization, accounting
- 802.1X roles: supplicant, authenticator, authentication server
- RADIUS versus TACACS+ use cases and transport/security considerations
- ACL direction, wildcard masks, implicit deny, rule order, object/port scope
- Secure management: SSH, HTTPS, AAA, role-based privilege, SNMPv3, logging, time sync, backups
- Layer 2 threats: rogue DHCP, ARP spoofing, MAC flooding, VLAN hopping and loops; controls include port security, DHCP snooping, Dynamic ARP Inspection, IP Source Guard, BPDU Guard, and segmentation where supported
- Threat modeling, least privilege, patching, secure defaults, and defense in depth

## 8. Automation and programmability

Know the value of APIs, structured data, version control, templates, idempotence, telemetry, and automation safety. Recognize JSON, REST, HTTP verbs/status codes, YAML, Python basics, and controller-based management. Automation should include pre-checks, change validation, error handling, secrets protection, and rollback.

## 9. Verification commands (authorized lab/device only)

Common IOS/IOS XE-style examples; exact syntax varies by platform and release:
```text
show running-config
show startup-config
show interfaces status
show interfaces trunk
show vlan brief
show spanning-tree
show etherchannel summary
show ip interface brief
show ip route
show ip ospf neighbor
show access-lists
show authentication sessions
show logging
```

Windows endpoint examples:
```powershell
ipconfig /all
ping 192.0.2.1
tracert example.com
nslookup example.com
route print
arp -a
Test-NetConnection example.com -Port 443
```

## 10. CCNA capstone

Design a small organization with HQ and two branches:
- User, server, guest, voice, and IoT VLANs
- IPv4 and IPv6 plan with room for growth
- Redundant switching and routed WAN paths
- OSPF or appropriate routing design
- DHCP relay, DNS, NTP, NAT, ACL and QoS rationale
- 802.1X and management-plane hardening
- Central logging and monitoring
- Diagram, configuration plan, verification commands, failure cases, rollback, and handover notes

## Cisco official references

- [CCNA certification and exam information](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html)
- [Cisco Networking Academy](https://www.netacad.com/)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)
- [Cisco IOS/IOS XE support and documentation](https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-software/tsd-products-support-series-home.html)
- [Cisco Enterprise Design Zone](https://www.cisco.com/c/en/us/solutions/enterprise-networks/enterprise-design-zone.html)
