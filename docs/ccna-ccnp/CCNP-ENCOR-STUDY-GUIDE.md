# CCNP Enterprise ENCOR Study Guide — Professional Enterprise Networking

## Scope

This guide introduces advanced enterprise topics commonly associated with Cisco's ENCOR core curriculum. It is a conceptual study aid, not a replacement for the current official exam blueprint, release-specific configuration guides, or hands-on course materials. Verify the current exam objectives at Cisco before studying for an exam.

## 1. Enterprise architecture

### Campus design
- Hierarchical campus designs: access, distribution, core; collapsed core and small-campus alternatives
- Layer 2 versus Layer 3 access tradeoffs, fault-domain size, convergence, summarization, and operational complexity
- High availability: redundant uplinks, gateway redundancy, control-plane resilience, failure-domain boundaries
- Campus segmentation: VRF, VLAN, ACL, TrustSec/SGT concepts, policy boundaries and identity context
- Design for scale, manageability, observability, security, and lifecycle rather than feature count alone

### WAN and branch
- Dedicated transport, broadband, cellular, MPLS concepts, IPsec overlays, and SD-WAN
- Underlay reachability versus overlay routing and control
- Path selection, application-aware policy, SLA measurement, failover, QoS, and segmentation
- Branch local breakout versus centralized inspection; consider latency, risk, bandwidth, and data policy
- Cloud on-ramp and SaaS performance visibility

### Data center and cloud
- Leaf-spine concepts, ECMP, east-west traffic, workload mobility, overlay networks, and segmentation
- Hybrid connectivity, route propagation, security policy consistency, and cloud-native controls
- Shared responsibility: network connectivity does not automatically provide workload or application authorization

## 2. Advanced routing

### OSPF
- Neighbor state machine and adjacency conditions
- Area design, backbone connectivity, stub/NSSA concepts, LSA types and flooding boundaries
- DR/BDR behavior, network types, cost, route summarization, filtering and redistribution risks
- Authentication, passive interfaces, timers, MTU mismatch, duplicate router IDs, and network type troubleshooting

### BGP
- eBGP/iBGP roles, attributes, best-path policy, next-hop reachability, local preference, AS path, MED, communities, route reflectors, and filtering
- Route advertisement versus route installation; policy control and loop prevention
- Prefix limits, max-prefix protection, RPKI/route validation concepts, and safe change practices
- Troubleshoot TCP session, neighbor state, address family, policy, next hop, and route selection independently

### Redistribution and route control
- Redistribution can create feedback loops, suboptimal paths, and inconsistent metrics.
- Use route tags, prefix lists, route maps, explicit boundaries, and documentation.
- Prefer controlled summarization and clear routing ownership.

## 3. Switching and campus control

- STP variants and root placement; edge-port protections; topology-change analysis
- EtherChannel negotiation and consistency; hashing and asymmetric flow considerations
- Multicast fundamentals: IGMP, PIM concepts, RP design, source/group state and troubleshooting
- First-hop redundancy, tracking, gateway failover and convergence
- Layer 2 security: DHCP snooping, DAI, IP Source Guard, storm control, port security and segmentation
- QoS: trust boundaries, marking, classification, queueing, shaping, policing, congestion management and end-to-end consistency

## 4. Infrastructure services and network virtualization

### VRF and segmentation
VRF separates routing tables; it does not automatically filter traffic between VRFs. Inter-VRF access requires explicit route leaking and security policy. Pair routing separation with firewall/ACL/identity-aware enforcement.

### Overlay and underlay
Understand underlay IP reachability, overlay encapsulation, control-plane distribution, VNI/segment mapping, MTU overhead, and endpoint learning. Verify encapsulation, reachability, and policy independently.

### Network virtualization
Study virtual switches/routers, hypervisor networks, cloud VPC/VNet, containers, service connectivity, and how telemetry and policy span physical and virtual environments.

## 5. Security and identity integration

- Secure management plane: dedicated management paths, AAA, RBAC, SSH/HTTPS, SNMPv3, certificate management, logging and backups
- Control-plane protection: filtering, policing, routing protocol authentication, infrastructure ACLs and secure defaults
- Data-plane segmentation: VRF, VLAN, ACL, firewall zones, TrustSec/SGT, workload policy and cloud security groups
- Identity-aware access: 802.1X, MAB tradeoffs, EAP methods, RADIUS, ISE policy, profiling, posture, guest/BYOD and supported enforcement
- Remote access: VPN, identity, MFA, endpoint trust, ZTNA concepts, application-scoped access
- Threat detection: flow analytics, endpoint telemetry, DNS/web controls, SIEM/XDR and incident response

## 6. Network assurance and telemetry

- SNMP polling/traps, syslog, streaming telemetry, NetFlow/IPFIX, SPAN/RSPAN/ERSPAN concepts
- Telemetry source coverage, sampling, flow direction, timestamp consistency, retention, data normalization and access control
- Baselines, thresholds, anomaly detection, service-level indicators and user experience
- Correlate routing/interface events with authentication, endpoint, firewall, DNS and application signals
- Avoid treating dashboards as proof; validate data quality and detection hypotheses

## 7. Automation and APIs

### Design fundamentals
- REST API resources, HTTP methods, status codes, authentication, pagination, rate limits and versioning
- JSON/YAML data models, Python, templates, source control, CI validation, inventory and intent
- Idempotence, diff-based change, pre/post checks, dry-run, rollback and audit
- Secrets management, least privilege, certificate verification, input validation and API abuse controls

### Automation pipeline
```mermaid
flowchart LR
  Intent[Requirements / source of truth] --> Validate[Schema and policy validation]
  Validate --> Plan[Generate change plan and diff]
  Plan --> Review[Peer review / approval]
  Review --> Pre[Pre-check and backup]
  Pre --> Deploy[Staged deployment]
  Deploy --> Verify[Post-check / telemetry]
  Verify --> Decision{Within acceptance?}
  Decision -- Yes --> Record[Commit state and audit]
  Decision -- No --> Rollback[Rollback / stop rollout]
  Rollback --> Review
```

## 8. Troubleshooting method

Use a hypothesis-driven sequence:
1. Identify scope and business impact.
2. Determine expected path and control points.
3. Confirm physical and interface state.
4. Confirm VLAN, trunk, STP, EtherChannel and gateway behavior.
5. Confirm address, ARP/ND, route, next hop, MTU and return path.
6. Check routing adjacency, route policy, redistribution, and convergence.
7. Check ACL, VRF, firewall, NAT, identity, and segmentation.
8. Check DNS, TLS, application and endpoint state.
9. Correlate logs and telemetry around the exact timestamp.
10. Change one variable, validate, and document rollback and root cause.

## 9. Professional scenario exercises

### Scenario A — OSPF adjacency not forming
Check matching area, network type, timers, authentication, MTU, subnet, passive state, router ID, ACL/firewall, and interface state. Identify which neighbor state is reached and what evidence supports the next hypothesis.

### Scenario B — BGP session established but route missing
Check address family activation, route origination, export/import policy, next hop, prefix filters, route validity, best-path selection, and RIB/FIB installation.

### Scenario C — Intermittent campus packet loss
Correlate interface errors/discards, duplex/speed, STP changes, EtherChannel member status, congestion/QoS, gateway failover, endpoint Wi-Fi/RF, and application latency.

### Scenario D — New NAC policy causes access regression
Compare matched policy and authorization attributes, endpoint type/profile, RADIUS logs, enforcement support, session reauthentication/CoA, and fallback behavior. Roll back if agreed success criteria fail.

### Scenario E — SD-WAN application path degrades
Compare underlay health, overlay state, SLA probes, application classification, selected path, tunnel MTU, QoS, local breakout, DNS, and provider path telemetry.

### Scenario F — Suspicious east-west traffic
Use flow and endpoint context to identify source/destination, normal baseline, identity, workload role, allowed policy, and impact. Contain through approved segmentation/endpoint/identity controls and preserve evidence.

## 10. Capstone: multi-site enterprise

Produce:
- Requirements, constraints, business criticality, user/device inventory, traffic matrix and risk register
- HLD: campus, branch, WAN, cloud, data center, OT/IoT, remote access, identity, segmentation, telemetry
- LLD: addressing, routing, VRF/VLAN, routing policy, ACL/SGT, authentication, firewall zones, HA, logging, API and operations
- Diagram set: physical/logical topology, routing, segmentation, NAC sequence, remote app path, telemetry and incident response
- Lab validation: normal flow, denied flow, failover, identity failure, routing failure, certificate issue, policy regression and rollback
- Operational deliverables: runbooks, change plan, monitoring, escalation packet, recovery plan and training notes

## Cisco official references

- [CCNP Enterprise certification](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccnp-enterprise/index.html)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)
- [Cisco Enterprise Design Zone](https://www.cisco.com/c/en/us/solutions/enterprise-networks/enterprise-design-zone.html)
- [Cisco SD-WAN documentation](https://www.cisco.com/c/en/us/support/routers/sd-wan/series.html)
- [Cisco IOS/IOS XE support and documentation](https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-software/tsd-products-support-series-home.html)
- [Cisco Catalyst Center](https://www.cisco.com/site/us/en/products/networking/catalyst-center/index.html)
- [Cisco Zero Trust](https://www.cisco.com/site/us/en/solutions/security/zero-trust/index.html)
