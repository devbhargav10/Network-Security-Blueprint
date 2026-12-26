# Network Security Blueprint

A structured enterprise networking, Cisco security, zero-trust, operations, troubleshooting, and hands-on defensive learning repository. It combines HLD/LLD design references, Cisco technology maps, CCNA-to-CCNP curriculum, network diagrams, labs, and operational guides.

> **Scope:** educational reference and learning material, not official Cisco courseware or an implementation guarantee. Product names, features, licensing, exam blueprints, and deployment models change. Validate production designs and exam study plans against current Cisco documentation.

## Start here

1. [Learning roadmap](docs/LEARNING-ROADMAP.md) — staged progression from fundamentals to enterprise security.
2. [HLD](docs/architecture/HLD-ENTERPRISE-NETWORK-SECURITY.md) — topology, zones, trust boundaries, security controls and resilience.
3. [LLD](docs/architecture/LLD-IDENTITY-ACCESS-AND-POSTURE.md) — Cisco ISE/NAC, identity, posture, policy, enforcement, dependencies and failure handling.
4. [Cisco technology map](docs/cisco/CISCO-TECHNOLOGY-MAP.md) — product roles, integration patterns, capability selection and limitations.
5. [CCNA + CCNP track](docs/ccna-ccnp/README.md) — syllabus, study guides, switching/routing labs and enterprise troubleshooting.
6. [Configuration cookbook](docs/configs/IOS-XE-CONFIG-COOKBOOK.md) — VLANs, STP, EtherChannel, HSRP, OSPF, BGP, NAT, VPN concepts, AAA and management hardening.\n7. [Cisco product deep dives](docs/cisco/products/PRODUCT-DEEP-DIVES.md) — ISE, Secure Firewall, Secure Access, Duo, Endpoint, SIEM/XDR, SD-WAN, SD-Access, Workload and OT.\n8. [Attack mapping and incident response](docs/playbooks/ATTACK-MAPPING-AND-IR-PLAYBOOKS.md) — ATT&CK mapping and response playbooks.\n9. [Network automation guide](docs/automation/NETWORK-AUTOMATION-PRACTICAL-GUIDE.md) — Python, Netmiko, Ansible, RESTCONF, API safety and CI.\n10. [Theory deep dives](docs/deep-dives/ENTERPRISE-NETWORK-SECURITY-THEORY.md) — PKI, EAP-TLS, DMARC, VXLAN/EVPN, IPv6, wireless, API security, QoS and governance.\n11. [Practice and design bank](docs/practice/CCNA-CCNP-QUESTION-AND-DESIGN-BANK.md) — small-topic questions, CCNP scenarios and presales exercises.\n12. [Network diagrams](docs/diagrams/README.md) — Mermaid architecture, packet paths, NAC and response flows.
7. [Security labs](docs/labs/README.md) — controlled, authorized defensive exercises.
8. [Troubleshooting handbook](docs/troubleshooting/TROUBLESHOOTING-HANDBOOK.md) — identity/access and network triage.

## Repository structure

```text
Network-Security-Blueprint/
├── README.md
├── CONTRIBUTING.md
└── docs/
    ├── architecture/       # HLD and LLD
    ├── cisco/              # Cisco portfolio, capability map and product deep dives
    ├── configs/            # IOS XE configuration cookbook
    ├── playbooks/          # ATT&CK mapping and incident response runbooks
    ├── automation/         # Python, Ansible, RESTCONF and safe pipeline
    ├── deep-dives/         # PKI, EAP-TLS, EVPN, IPv6, API, QoS and frameworks
    ├── practice/           # CCNA/CCNP practice and enterprise design prompts
    ├── ccna-ccnp/          # CCNA, CCNP ENCOR, labs, troubleshooting, official sources
    ├── diagrams/           # Mermaid network/security diagrams
    ├── labs/               # Defensive hands-on and tabletop exercises
    ├── troubleshooting/    # Operational diagnostic handbook
    └── LEARNING-ROADMAP.md  # Staged learning plan
```

## Core learning model

**Connect → Identify → Assess → Authorize → Protect → Observe → Respond → Recover → Improve**

Learn the networking behavior first, understand the business/security requirement, then map to suitable Cisco or interoperable controls. Use a fictional enterprise as the repeatable case study.

## Topics

- Ethernet, TCP/IP, IPv4/IPv6, subnetting, VLANs, switching, STP, EtherChannel, routing, OSPF, BGP concepts, DNS, DHCP, NAT, ACLs, QoS, wireless, VPN and WAN
- Enterprise campus, branch, data center, cloud, segmentation, VRF, underlay/overlay, resilience, telemetry and network assurance
- AAA, 802.1X, EAP, RADIUS, TACACS+, identity, posture, profiling, guest/BYOD and TrustSec/SGT concepts
- Cisco ISE, Duo, Secure Access, Secure Client, Secure Firewall, Umbrella, Secure Endpoint, Secure Email, Secure Network Analytics, XDR, Splunk, Talos
- Catalyst, Catalyst Center, Meraki, SD-WAN, ThousandEyes, Secure Workload, Cyber Vision/Industrial Threat Defense and AI Defense
- Security operations, troubleshooting, automation/API design, incident response, change control, rollback and recovery
- CCNA foundations and CCNP Enterprise core/advanced study path

## How to use

- Read HLD before LLD; understand requirements and trust boundaries before product configuration.
- Use diagrams as logical models, not exact vendor deployment drawings.
- Run labs only in a network you own or are explicitly authorized to test.
- Record assumptions, platform/software versions, expected and observed behavior, evidence, rollback and lessons.
- For product configuration, use the official Cisco references in the relevant guide and validate release/licensing support.
- For certification study, follow Cisco's current exam blueprint. The CCNA blueprint is transitioning in 2027; see the [exam-version note](docs/ccna-ccnp/README.md).

## Official starting points

- [Cisco Security portfolio](https://www.cisco.com/site/us/en/products/security/index.html)
- [Cisco Network Security](https://www.cisco.com/site/us/en/products/security/network-security/index.html)
- [Cisco Zero Trust](https://www.cisco.com/site/us/en/solutions/security/zero-trust/index.html)
- [Cisco CCNA](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html)
- [Cisco CCNP Enterprise](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccnp-enterprise/index.html)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)

See [CONTRIBUTING.md](CONTRIBUTING.md) for standards for technical content, diagrams, labs, and safe documentation.
