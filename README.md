# Network Security Blueprint

A structured, vendor-aware learning and design repository for enterprise networking, Cisco security technologies, zero-trust access, network operations, troubleshooting, and hands-on defensive labs.

> **Purpose:** understand how an enterprise network is designed, how identity and device posture shape access, how Cisco products fit into a layered architecture, and how to operate and troubleshoot those controls safely.
>
> **Scope note:** this is an educational reference architecture and lab guide. Product capabilities, licensing, deployment models, and names evolve; validate production designs against current Cisco documentation and your organization's requirements.

## Start here

1. [Learning roadmap](docs/LEARNING-ROADMAP.md) — staged progression from networking basics to enterprise security operations.
2. [High-Level Design (HLD)](docs/architecture/HLD-ENTERPRISE-NETWORK-SECURITY.md) — enterprise topology, zones, trust boundaries, and control-plane design.
3. [Low-Level Design (LLD)](docs/architecture/LLD-IDENTITY-ACCESS-AND-POSTURE.md) — policy flow, components, interfaces, decision logic, and operational details.
4. [Cisco technology map](docs/cisco/CISCO-TECHNOLOGY-MAP.md) — product roles, integration patterns, and selection boundaries.
5. [Network diagrams](docs/diagrams/README.md) — Mermaid architecture and packet-flow diagrams.
6. [Security labs](docs/labs/README.md) — safe, controlled, defensive exercises.
7. [Troubleshooting handbook](docs/troubleshooting/TROUBLESHOOTING-HANDBOOK.md) — layered triage and common identity/access failures.

## Repository structure

```text
Network-Security-Blueprint/
├── README.md
├── docs/
│   ├── architecture/
│   │   ├── HLD-ENTERPRISE-NETWORK-SECURITY.md
│   │   └── LLD-IDENTITY-ACCESS-AND-POSTURE.md
│   ├── cisco/
│   │   └── CISCO-TECHNOLOGY-MAP.md
│   ├── diagrams/
│   │   └── README.md
│   ├── labs/
│   │   └── README.md
│   ├── troubleshooting/
│   │   └── TROUBLESHOOTING-HANDBOOK.md
│   └── LEARNING-ROADMAP.md
└── CONTRIBUTING.md
```

## Core learning model

**Connect → Identify → Assess → Authorize → Protect → Observe → Respond → Recover → Improve**

This blueprint uses a fictional enterprise as a repeatable reference case. Designs are vendor-aware but should explain the security outcome first, then map to Cisco and other technologies where appropriate.

## Topics covered

- Ethernet, TCP/IP, subnetting, VLANs, routing, DNS, DHCP, NAT, ACLs, wireless, VPNs
- Segmentation, network access control, 802.1X, RADIUS, TACACS+, identity and device profiling
- Cisco ISE, Duo, Secure Access, Secure Client, Secure Firewall, Umbrella, Secure Endpoint, Secure Email, Secure Network Analytics, XDR, Splunk, Talos
- Catalyst, Catalyst Center, Meraki, SD-WAN, ThousandEyes, TrustSec/SGT, Secure Workload, Cyber Vision and AI Defense
- Zero trust, least privilege, posture, telemetry, incident response, resilient design and change management
- Safe lab planning, troubleshooting methods, architecture diagrams and a staged learning roadmap

## How to use this repository

- Read HLD before LLD; understand the business/security problem before memorizing products.
- Use Mermaid diagrams as conceptual maps, not exact vendor deployment drawings.
- Run labs only in a network you own or are explicitly authorized to test.
- Record assumptions, evidence, expected behavior, observed behavior, rollback, and lessons learned.
- For product-specific configuration, use the official Cisco documentation linked in the relevant guide.

## Documentation status

This is a growing learning blueprint. HLD/LLD and the initial product, lab, troubleshooting, diagram, and roadmap guides establish the baseline. Product-specific implementation guides and lab expansions can be added iteratively.

## References

- [Cisco Security portfolio](https://www.cisco.com/site/us/en/products/security/index.html)
- [Cisco Network Security](https://www.cisco.com/site/us/en/products/security/network-security/index.html)
- [Cisco Zero Trust](https://www.cisco.com/site/us/en/solutions/security/zero-trust/index.html)
- [Cisco software portfolio](https://www.cisco.com/site/us/en/products/software/index.html)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for documentation and diagram standards.
