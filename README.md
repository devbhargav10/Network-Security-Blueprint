# Network Security Blueprint

A practical reference for enterprise networking, Cisco security technologies, zero-trust architecture, network operations, troubleshooting, and defensive lab design.

The repository brings architecture references, product capability maps, CCNA-to-CCNP learning material, configuration examples, diagrams, and operational playbooks into one place.

> **Scope:** Independent educational material, not official Cisco courseware or a production deployment guarantee. Validate product capabilities, licensing, commands, and exam objectives against current vendor documentation.

## Start here

1. [Learning roadmap](docs/LEARNING-ROADMAP.md)
2. [Enterprise HLD](docs/architecture/HLD-ENTERPRISE-NETWORK-SECURITY.md)
3. [Identity and posture LLD](docs/architecture/LLD-IDENTITY-ACCESS-AND-POSTURE.md)
4. [Cisco technology map](docs/cisco/CISCO-TECHNOLOGY-MAP.md)
5. [CCNA and CCNP track](docs/ccna-ccnp/README.md)
6. [IOS XE configuration cookbook](docs/configs/IOS-XE-CONFIG-COOKBOOK.md)
7. [Cisco product deep dives](docs/cisco/products/PRODUCT-DEEP-DIVES.md)
8. [Attack mapping and incident response](docs/playbooks/ATTACK-MAPPING-AND-IR-PLAYBOOKS.md)
9. [Network automation guide](docs/automation/NETWORK-AUTOMATION-PRACTICAL-GUIDE.md)
10. [Enterprise security theory](docs/deep-dives/ENTERPRISE-NETWORK-SECURITY-THEORY.md)
11. [Practice and design bank](docs/practice/CCNA-CCNP-QUESTION-AND-DESIGN-BANK.md)
12. [Network diagrams](docs/diagrams/README.md)
13. [Security labs](docs/labs/README.md)
14. [Troubleshooting handbook](docs/troubleshooting/TROUBLESHOOTING-HANDBOOK.md)

## What you will find

- **Networking fundamentals:** Ethernet, TCP/IP, IPv4/IPv6, subnetting, VLANs, STP, EtherChannel, routing, OSPF, BGP, DNS, DHCP, NAT, ACLs, QoS, wireless, VPN, and WAN.
- **Enterprise architecture:** campus, branch, data centre, cloud connectivity, segmentation, VRF, underlay/overlay, resilience, and telemetry.
- **Identity and access:** AAA, 802.1X, EAP, RADIUS, TACACS+, profiling, posture, guest/BYOD, and TrustSec/SGT concepts.
- **Cisco security:** ISE, Duo, Secure Access, Secure Client, Secure Firewall, Umbrella, Secure Endpoint, Secure Email, Secure Network Analytics, and XDR.
- **Operations:** troubleshooting, automation, incident response, change control, rollback, and recovery.
- **Certification learning:** CCNA foundations and CCNP Enterprise topics.

## Learning model

**Connect → Identify → Assess → Authorize → Protect → Observe → Respond → Recover → Improve**

Start with network behaviour and business requirements. Then evaluate which controls and products fit the use case. Diagrams are logical models, not vendor-certified deployment drawings.

## Repository structure

```text
docs/
├── architecture/       # HLD and LLD references
├── automation/         # Network automation and API practices
├── ccna-ccnp/          # Certification learning path and labs
├── cisco/              # Product maps and deep dives
├── configs/            # IOS XE configuration cookbook
├── deep-dives/         # Security and networking theory
├── diagrams/           # Mermaid diagrams and packet flows
├── labs/               # Authorized defensive exercises
├── playbooks/          # Attack mapping and incident response
├── practice/           # Questions and design exercises
└── troubleshooting/    # Operational troubleshooting guides
```

## How to use the material

- Read the HLD before the LLD. Understand requirements and trust boundaries before configuration.
- Treat configuration snippets as starting points. Check platform, software release, licensing, and syntax first.
- Run labs only on systems and networks you own or are explicitly authorized to test.
- Record assumptions, expected behaviour, observed results, evidence, rollback steps, and lessons learned.
- Use the official references linked from each guide for product-specific decisions.
- Follow the current Cisco exam blueprint when preparing for certification; exam versions and objectives change.

## Official starting points

- [Cisco Security portfolio](https://www.cisco.com/site/us/en/products/security/index.html)
- [Cisco Network Security](https://www.cisco.com/site/us/en/products/security/network-security/index.html)
- [Cisco Zero Trust](https://www.cisco.com/site/us/en/solutions/security/zero-trust/index.html)
- [Cisco CCNA](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccna/index.html)
- [Cisco CCNP Enterprise](https://www.cisco.com/site/us/en/learn/training-certifications/certifications/enterprise/ccnp-enterprise/index.html)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)

See [CONTRIBUTING.md](CONTRIBUTING.md) for standards for technical content, diagrams, and labs.
