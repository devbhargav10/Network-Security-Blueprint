# Learning Roadmap: Network and Cisco Security

A progressive path from foundational networking to enterprise architecture and security operations. Each stage has a deliverable; move forward when you can explain and demonstrate the outcome, not merely recognize product names.

## Stage 1 — Networking foundations
**Learn:** Ethernet, MAC/IP, ARP, IPv4/IPv6, subnetting, TCP/UDP, ports, DNS, DHCP, NAT, routing, VLANs.

**Practice:** draw a packet path from laptop to internet and explain every hop.

**Deliverable:** subnet plan, VLAN plan, packet-flow diagram, and basic troubleshooting notes.

## Stage 2 — Switching, routing, and wireless
**Learn:** access/trunk, STP, inter-VLAN routing, OSPF/BGP concepts, ACLs, QoS, WLAN architecture, roaming, redundancy.

**Practice:** create a small multi-VLAN topology in a simulator; test allowed and denied flows.

**Deliverable:** campus topology and access matrix.

## Stage 3 — Security fundamentals
**Learn:** threat modeling, defense in depth, least privilege, segmentation, certificates, encryption, logging, vulnerability and patch management.

**Practice:** threat-model the mini-enterprise and identify trust boundaries.

**Deliverable:** threat model with risk, control, owner, and residual risk.

## Stage 4 — Identity and authentication
**Learn:** AAA, 802.1X, EAP, RADIUS, TACACS+, certificates, MFA, identity groups and authorization.

**Practice:** diagram endpoint–switch/AP–RADIUS–identity provider sequence.

**Deliverable:** authentication and authorization decision matrix.

## Stage 5 — Cisco ISE and network access control
**Learn:** policy sets, authentication/authorization, profiling, guest/BYOD, posture concepts, TrustSec/SGT, supported integrations and operational dependencies.

**Practice:** tabletop policy cases and, if available, isolated lab testing with supported equipment.

**Deliverable:** ISE-oriented LLD, policy matrix, test plan, and failure-mode runbook.

## Stage 6 — Firewall, VPN, and secure access
**Learn:** zones, NAT, stateful inspection, HA, remote access, VPN versus ZTNA concepts, Secure Access, Secure Client, Secure Firewall, Umbrella.

**Practice:** design internet, branch, remote-user, and private-app traffic paths.

**Deliverable:** traffic-flow and enforcement-point diagram with failure behavior.

## Stage 7 — Endpoint, email, and web security
**Learn:** EDR/XDR concepts, Secure Endpoint, Secure Email Threat Defense, DNS/web controls, phishing lifecycle, endpoint isolation.

**Practice:** defensive tabletop from malicious email to endpoint alert and containment.

**Deliverable:** detection/response timeline and containment playbook.

## Stage 8 — Campus, branch, cloud, and OT
**Learn:** Catalyst, Catalyst Center, Meraki, SD-WAN, cloud networking, workload segmentation, Cyber Vision/Industrial Threat Defense, IoT constraints.

**Practice:** map user, guest, IoT, server, admin, and OT zones and their required flows.

**Deliverable:** segmented HLD with control ownership and resilience notes.

## Stage 9 — Monitoring and security operations
**Learn:** flow telemetry, Secure Network Analytics, SIEM/Splunk ES, XDR, Talos intelligence, detections, incident triage, case management.

**Practice:** correlate synthetic identity, endpoint, and network events.

**Deliverable:** detection hypothesis, evidence requirements, response workflow, and false-positive analysis.

## Stage 10 — Troubleshooting and resilience
**Learn:** systematic fault isolation, RADIUS/DNS/DHCP/certificate failures, HA, backup/restore, change control, performance and user experience.

**Practice:** use the troubleshooting handbook against scenarios.

**Deliverable:** escalation packet, rollback plan, and post-incident review.

## Stage 11 — HLD, LLD, and presales design
**Learn:** requirements discovery, assumptions, constraints, sizing inputs, capability mapping, risk, migration, acceptance criteria, and stakeholder communication.

**Practice:** design the fictional ABC Enterprise using this repository.

**Deliverable:** HLD, LLD, BOM assumptions (not vendor quote), migration plan, risk register, and customer-facing explanation.

## Stage 12 — Advanced and continuous learning
**Explore:** zero trust maturity, hybrid mesh security, AI application security, industrial security, cloud-native controls, automation/API integrations, and evolving Cisco portfolio.

**Deliverable:** a research note with problem statement, architecture, product/version evidence, threat model, limitations, lab validation, and references.

## Progress tracker

- [ ] Stage 1 — Networking foundations
- [ ] Stage 2 — Switching, routing, and wireless
- [ ] Stage 3 — Security fundamentals
- [ ] Stage 4 — Identity and authentication
- [ ] Stage 5 — Cisco ISE and NAC
- [ ] Stage 6 — Firewall, VPN, and secure access
- [ ] Stage 7 — Endpoint, email, and web security
- [ ] Stage 8 — Campus, branch, cloud, and OT
- [ ] Stage 9 — Monitoring and security operations
- [ ] Stage 10 — Troubleshooting and resilience
- [ ] Stage 11 — HLD, LLD, and presales design
- [ ] Stage 12 — Advanced and continuous learning
