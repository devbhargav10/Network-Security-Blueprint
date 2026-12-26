# CCNP Enterprise Topic-by-Topic Master Handbook

This handbook explains the small building blocks behind enterprise networking. It is a study companion, not a substitute for Cisco's current exam blueprint or release-specific configuration guides. Build each topic in a lab and document actual outputs.

## How to study a topic
For every concept answer: What problem does it solve? What is the packet/control-plane flow? What assumptions does it depend on? What breaks it? How do I verify it? What security and scale trade-offs exist? How would I explain it to a customer?

## 1. Ethernet and switching internals
### MAC address and frame
Ethernet forwarding uses destination MAC addresses within a Layer-2 domain. Switches learn source MAC-to-port mappings in the CAM table, then forward known unicast, flood unknown unicast/broadcast within the VLAN, and filter when destination is learned on the ingress port. MAC learning is dynamic and ages; loops can cause MAC flapping and broadcast storms.

### VLAN and 802.1Q
A VLAN is a logical broadcast domain. Access ports typically carry one VLAN; trunks carry multiple VLANs using 802.1Q tags. Native VLAN handling is platform-dependent but commonly represents untagged trunk frames. VLANs separate Layer 2, but inter-VLAN routing or other paths can still connect them; VLAN alone is not a security policy.

### Trunk negotiation and hardening
Understand static trunk configuration, DTP behavior where present, allowed VLAN list, native VLAN consistency, unused VLANs and disabling unnecessary negotiation. Verify the actual operational mode rather than trusting intended config.

### STP family
STP prevents loops by building a logical tree. Root election uses bridge ID; path cost determines root-port selection; designated ports represent segments; alternate paths block/ discard. RSTP improves convergence; PVST variants operate per VLAN; MST maps VLANs to instances to reduce control-plane scale. Learn topology changes, BPDU behavior, root guard, loop guard, BPDU guard and edge/PortFast distinctions.

### EtherChannel
Bundles physical links into one logical interface. LACP negotiates membership; PAgP is Cisco-specific on supported platforms; static mode does not negotiate. Member consistency is essential. Load balancing usually hashes flows, so one flow may not use every link's bandwidth. Troubleshoot suspended members, min-links, mismatched trunk settings and hashing expectations.

### Layer-2 security
DHCP snooping builds trusted/untrusted port bindings; Dynamic ARP Inspection validates ARP against bindings or configured trust; IP Source Guard constrains source IP/MAC/port; port security limits learned MACs. These controls depend on correct trust boundaries and DHCP/ARP behavior. They do not replace identity-based NAC.

## 2. IPv4, IPv6 and addressing
### Subnetting
A prefix defines network bits; host bits identify addresses within the subnet. Plan subnets around host counts, growth, summarization and boundaries. Calculate network, broadcast (IPv4), usable range, mask and overlap. Route aggregation reduces table size but can hide more-specific reachability failures.

### ARP and neighbor discovery
IPv4 ARP resolves local next-hop IPv4 to MAC. A host ARPs for its gateway when destination is off-subnet, not usually for the remote host. IPv6 Neighbor Discovery uses ICMPv6 and includes router discovery and address-resolution functions. Protect against spoofing while preserving required protocol messages.

### IPv4 forwarding
Host compares destination with local prefix; on-link traffic resolves destination MAC; off-link traffic resolves default-gateway MAC. Router decrements TTL, checks route, applies forwarding policy and rewrites Layer-2 header. NAT/ACL/QoS may alter or inspect the path depending on device.

### IPv6
Learn global, link-local, unique-local and multicast addresses; SLAAC, DHCPv6, RA flags, prefix length, neighbor discovery, ICMPv6, extension headers, dual-stack transition risks and IPv6 routing. Security policy must be parity with IPv4; “no IPv6 design” can still mean IPv6 is active.

## 3. Routing foundations
### RIB versus FIB
The Routing Information Base holds route candidates and selected routing decisions; the Forwarding Information Base is optimized for packet forwarding. A route can exist in protocol database but not be installed or used due to policy, next-hop resolution or better route selection.

### Longest-prefix match and route preference
Forwarding selects the most specific matching prefix. When multiple route sources offer the same prefix, routing protocol preference/administrative distance and metric rules select a candidate; exact behavior is vendor-specific. Do not confuse longest-prefix matching with route-source preference.

### Static, default and floating routes
Static routes are explicit, simple and often useful for controlled boundaries. Default routes cover destinations without more-specific entries. Floating static routes use a less-preferred distance to provide backup; they only work if failure detection removes or invalidates the primary route. Track interfaces, next-hop reachability and recursive resolution.

### OSPF
OSPF is a link-state IGP. Routers form adjacencies, synchronize LSDBs, flood LSAs within defined scope and run SPF to compute routes. Learn router ID, neighbor states, DR/BDR on broadcast networks, point-to-point behavior, area 0/backbone, stub/NSSA concepts, LSA types, cost, summarization, authentication, passive interfaces and route filtering limitations.

Troubleshoot in dependency order: interface up/up and IP → reachability → matching area/network type/timers/authentication → neighbor state → LSDB consistency → route calculation/filters → RIB/FIB and end-to-end packet path.

### BGP
BGP is a path-vector policy protocol. TCP session establishment does not prove route exchange. Learn ASN, eBGP/iBGP, AFI/SAFI, next-hop reachability, route origination, import/export policy, attributes (weight vendor-local, local preference, AS_PATH, origin, MED, communities), best-path logic, route reflectors, confederations conceptually, maximum-prefix, dampening considerations and convergence trade-offs.

A safe design defines what routes each peer may send/receive, default route behavior, community policy, prefix limits, redundancy, monitoring and failure testing. Prevent accidental transit and route leaks.

### Redistribution
Redistribution imports routes between protocols or domains. It can lose protocol-specific attributes and create loops, duplicate paths, unexpected defaults or metric problems. Use explicit route maps/prefix filters, tags, boundaries, summarization and a documented source-of-truth for each prefix. Test failure and withdrawal behavior.

## 4. High availability and first-hop redundancy
HSRP/VRRP/GLBP concepts provide a virtual gateway or load-sharing gateway behavior depending on protocol. Learn active/standby election, hello/hold timers, priority, preemption, interface/object tracking, state transitions and failback. Gateway redundancy does not guarantee upstream route health; tracking and end-to-end validation matter. Test ARP/ND cache convergence and application session behavior.

## 5. WAN and enterprise edge
### MPLS concepts
Understand provider label switching, LSPs, PE/P routers, VRF separation and customer routing exchange at a conceptual level. Customer does not automatically control provider core; define handoff, route policy, SLA and troubleshooting ownership.

### DMVPN / IPsec / secure tunnels
Learn tunnel endpoints, underlay reachability, IKE negotiation, peer identity, key exchange, IPsec data protection, routing over tunnels, MTU/MSS, NAT traversal, rekeying and monitoring. Tunnel “up” may not mean application path works. Use current supported design guides and secure cryptographic settings.

### SD-WAN
Separate underlay connectivity from overlay control and data plane. Understand edge onboarding, controller/orchestrator roles, policy distribution, app-aware routing, segmentation, transport SLA, failover, local breakout and centralized assurance. Security architecture must explain where DNS, web, SaaS and private-app traffic is inspected.

## 6. QoS and traffic engineering
Classify traffic, mark it, trust or remark at boundaries, queue during congestion and police/shape where appropriate. Learn DSCP/CoS mapping, class maps, policy maps, priority queues, bandwidth guarantees, WRED concepts, shaping vs policing and end-to-end marking. A priority queue must be bounded to prevent starvation. QoS is meaningful at bottlenecks; it cannot create capacity.

## 7. Multicast
Multicast sends one stream to interested receivers rather than separate unicast copies. Learn source/group (S,G), (*,G), IGMP receiver membership, PIM sparse/dense concepts, RP role, RPF check, multicast routing table and boundary control. Troubleshoot receiver join, source reachability, RPF interface, RP mapping, TTL, ACL and VLAN snooping. Security and scale require explicit scope and monitoring.

## 8. Wireless enterprise
Learn RF basics (channel, power, interference, SNR), AP/controller/cloud management roles, SSID-to-policy mapping, roaming, RADIUS/802.1X, WPA2/WPA3 enterprise, guest isolation, rogue detection, management-frame protection and client compatibility. Troubleshoot RF first, then DHCP/DNS, authentication, authorization, roaming and application path. A successful association is not equivalent to successful network access.

## 9. VRF and segmentation
VRF creates separate routing tables; interfaces and routes are assigned to a context. Route leaking intentionally connects contexts and must be constrained. VRF is routing separation, not by itself complete security: enforce traffic policy, control shared services, protect management plane and monitor inter-VRF flows.

### TrustSec / SGT
SGTs label traffic based on identity/context; policy can express group-to-group permissions. Learn classification, tag propagation, SXP vs inline transport, enforcement points, matrix design, unsupported path behavior and visibility. Verify that every path preserves or correctly maps the intended identity label.

## 10. Data center overlay: VXLAN and EVPN
Underlay provides IP reachability between VTEPs. VXLAN encapsulates tenant Ethernet in UDP/IP; VNI identifies overlay segment. EVPN uses BGP as control plane for MAC/IP and other reachability. Learn leaf/spine, VTEP, L2VNI/L3VNI, anycast gateway, symmetric IRB, route targets, multihoming, ARP/ND suppression, MTU and failure domains. Diagnose underlay before overlay; inspect VTEP reachability, BGP EVPN routes, VNI mapping and endpoint MAC/IP bindings.

## 11. Network security services
### ACLs
Understand ordered rules, implicit deny where applicable, wildcard/prefix matching, direction, interface/zone context, logging and stateful vs stateless differences. Test both directions and include control-plane dependencies such as DNS, DHCP, NTP, identity, management and return traffic.

### Firewall state and zones
Stateful inspection tracks sessions; zone policy defines allowed inter-zone initiation and handling. Asymmetric routing can break stateful flows. NAT and inspection order differ by platform. Design rule ownership, logging, hit counts, exceptions, expiry and change control.

### TLS inspection
TLS decryption can improve inspection but introduces privacy, legal, certificate, pinning, capacity and trust issues. Use scoped policy and explicit bypasses; protect inspection CA private keys. Validate user experience and sensitive-data handling.

### VPN
Remote access and site-to-site VPN differ in identity, routing, endpoint trust, split/full tunnel and policy scope. Strong MFA, device posture, key/certificate lifecycle, DNS, route overlap, MTU and logging are critical. ZTNA can provide narrower app access but is not universal for every legacy protocol.

## 12. AAA, NAC and identity
### 802.1X roles
Supplicant is endpoint software; authenticator is switch/AP; authentication server (often ISE) evaluates EAP/RADIUS. Learn EAPOL, RADIUS packet flow, Access-Request/Challenge/Accept/Reject, session attributes, reauthentication and fail policy.

### EAP methods and certificates
EAP is a framework; EAP-TLS uses certificates and mutual authentication. Validate certificate chain, name, dates, EKU, private-key availability, revocation, clock and trust stores. Identity mapping and authorization are separate steps.

### RADIUS vs TACACS+
RADIUS is widely used for network access; TACACS+ is commonly used for device administration and separates authentication/authorization/accounting behavior. Learn shared secrets, source interfaces, timeout/retry, dead-server handling, accounting, command sets and local fallback.

### MAB, profiling and posture
MAB identifies a device by MAC and is weaker than cryptographic authentication. Profiling infers device type from telemetry; confidence can be imperfect. Posture assesses endpoint health/context and may lead to remediation access. Define stale data, unknown device, false positive, exception expiry and critical-auth behavior.

### CoA and quarantine
Change of Authorization can update an active session after policy changes; device support and transport behavior vary. Quarantine must be tightly scoped, logged and reversible. Confirm enforcement actually occurred; policy decision alone does not prove device isolation.

## 13. Telemetry and assurance
Learn syslog severity/facility, SNMPv3, streaming telemetry, NetFlow/IPFIX, SPAN/TAP, packet capture, NTP, API metrics and event correlation. Data needs accurate timestamps, stable identity, normalized fields, retention, privacy, access control and owner. Monitoring must answer a question; collecting without use creates cost and alert fatigue.

## 14. Security operations
### SIEM use case
Define hypothesis, sources, normalized fields, analytic, baseline, threshold, severity, owner, evidence, response and safe validation. Detection should be tested after deployment and after changes.

### Incident response
Validate → scope → contain → eradicate → recover → lessons. Preserve evidence and timeline; coordinate critical systems/OT; ensure containment is authorized and reversible where possible. Avoid destructive response that removes evidence or interrupts safety systems.

### Resilience
Backup security includes isolation, immutable/offline copies, separate credentials, retention and restore tests. RPO measures tolerable data loss; RTO measures target time to restore service. Test clean recovery and dependency order, not just backup success.

## 15. Automation and programmability
Learn Python basics, structured data, APIs, authentication, TLS, pagination, rate limiting, retries, idempotency, error handling, YANG, NETCONF, RESTCONF, Ansible, Git, CI, test doubles and secret handling. Begin with read-only discovery. For writes use intent, diff, review, lab, pilot, staged rollout, health check and rollback. A timeout can leave an operation completed; design safe retry and state reconciliation.

## 16. Troubleshooting method
Use a layered but path-aware workflow:
1. Define symptom, scope, start time, recent changes and business impact.
2. Check physical/link, VLAN, addressing, ARP/ND and gateway.
3. Check routing, next-hop, VRF, ACL, NAT, MTU and asymmetric path.
4. Check DNS, DHCP, identity, certificates and application dependencies.
5. Check control-plane neighbor/session health and route installation.
6. Check security inspection, policy logs, endpoint posture and telemetry.
7. Compare a working path, capture packets, test one hypothesis at a time.
8. Restore service safely, record evidence and prevent recurrence.

Useful IOS XE commands (platform/release dependent): `show interfaces status`, `show interfaces counters errors`, `show vlan brief`, `show interfaces trunk`, `show spanning-tree`, `show etherchannel summary`, `show mac address-table`, `show ip interface brief`, `show ip route`, `show ip ospf neighbor`, `show ip ospf database`, `show ip bgp summary`, `show standby brief`, `show access-lists`, `show logging`, `show platform` and supported packet captures.

## 17. CCNP-style integrated design challenge
Design a 3-campus enterprise with dual WAN, OSPF campus routing, BGP provider edge, segmented user/server/guest/IoT/admin zones, ISE 802.1X, TrustSec or ACL enforcement, Secure Firewall internet/DMZ boundary, remote access or ZTNA, wireless guest isolation, SIEM telemetry, protected backups and automated configuration validation.

Submit:
- HLD with trust boundaries and traffic flows
- LLD with addressing, routing, VLAN/VRF, identity, policy and failover
- Allowed-flow matrix and route-policy table
- Config snippets with platform/version caveats
- Test plan for permitted/denied traffic and failover
- Troubleshooting decision trees
- Incident response runbook
- Automation pipeline and rollback
- Risk register, operational ownership and source references

## References
- Cisco CCNP Enterprise: https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccnp-enterprise/index.html
- Cisco ENCOR: https://www.cisco.com/site/us/en/learn/training-certifications/exams/350-401-encor.html
- Cisco IOS XE configuration guides: https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-xe/products-installation-and-configuration-guides-list.html
- Cisco Learning Network: https://learningnetwork.cisco.com/
- Cisco exam topics: https://www.cisco.com/site/us/en/learn/training-certifications/exams.html

