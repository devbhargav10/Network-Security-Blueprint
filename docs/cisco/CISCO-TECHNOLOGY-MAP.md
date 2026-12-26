# Cisco Technology Map: Roles, Integrations, and Boundaries

## How to read this guide

Start with the security outcome, then select a product or combination of controls. Product names, packaging, licensing, and deployment choices change; use Cisco's current documentation and account-specific licensing information before implementation.

## Identity, access, and zero trust

### Cisco Identity Services Engine (ISE)
**Role:** network access control and policy services for wired, wireless, VPN, and supported network access integrations. Common concepts include 802.1X, RADIUS, profiling, guest/BYOD, posture integrations, authorization policy, TrustSec/SGT, and pxGrid ecosystem integrations.

**Typical use:** identify a user/device at the access edge and return an authorization result that the network device can enforce.

**Not a universal replacement for:** application authorization, endpoint EDR, firewall inspection, or cloud identity governance.

### Cisco Duo
**Role:** MFA and access security capabilities that help verify user identity and apply access controls in supported scenarios.

**Typical use:** add a stronger authentication step or access policy to supported applications and remote access.

**Design note:** MFA confirms an identity factor; it does not alone establish device health or guarantee least-privilege application access.

### Cisco Secure Access
**Role:** cloud-delivered security and access capabilities for users connecting to internet, SaaS, and private applications; feature sets and packaging may include ZTNA, secure web gateway, DNS security, cloud firewall, CASB/DLP or related controls depending on current offer and deployment.

**Typical use:** apply identity/context-aware access and cloud security controls to remote or distributed users.

**Design note:** validate traffic steering, private-app connector architecture, inspection scope, data residency, and feature licensing.

### Cisco Secure Client
**Role:** endpoint client that supports secure connectivity and associated security modules/integrations, depending on configuration and license.

**Typical use:** remote access VPN or supported Secure Access/endpoint security integrations.

**Design note:** a client is not itself the policy authority; it relies on configured services and enforcement.

## Network and perimeter controls

### Cisco Secure Firewall
**Role:** stateful firewall and threat-defense capabilities for perimeter, data center, and segmentation use cases.

**Typical use:** control north-south and selected east-west traffic, inspect flows, enforce policy, and integrate security services.

**Design note:** define routing, HA, NAT, zones, rule ownership, inspection exceptions, and logging before deployment.

### Cisco Umbrella
**Role:** cloud-delivered DNS-layer and broader internet security capabilities; available functionality depends on current package and configuration.

**Typical use:** protect users and roaming endpoints against risky domains and apply internet policy.

**Design note:** DNS enforcement does not equal full payload inspection; understand encrypted DNS, roaming, bypasses, and routing coverage.

### Cisco Secure Endpoint
**Role:** endpoint detection and response / endpoint security visibility and response capabilities.

**Typical use:** endpoint telemetry, threat detection, investigation, and approved containment workflows.

**Design note:** define agent coverage, exclusions, operating-system support, retention, and response authorization.

### Cisco Secure Email Threat Defense
**Role:** email security against phishing, malicious attachments, and related email-borne threats in supported deployment models.

**Typical use:** reduce initial compromise and provide email telemetry for investigation.

**Design note:** integrate reporting, user awareness, mailbox controls, and incident handling.

## Detection and security operations

### Cisco Secure Network Analytics
**Role:** network behavior and flow-based analytics to identify suspicious activity and policy violations.

**Typical use:** detect unusual communication, lateral movement signals, or compromised hosts through network telemetry.

**Design note:** telemetry coverage, baselines, and false-positive tuning are critical.

### Cisco XDR
**Role:** cross-domain detection, investigation, and response workflows across supported security telemetry sources.

**Typical use:** correlate identity, endpoint, network, email, and cloud signals into investigation and response.

**Design note:** confirm source integrations, response permissions, and analyst workflow ownership.

### Splunk Enterprise Security
**Role:** SIEM and security analytics on normalized data, detections, cases, and investigation workflows.

**Typical use:** centralize logs, correlate events, build detections, and support SOC processes.

**Design note:** ingestion cost, data quality, use-case maintenance, retention, and RBAC matter as much as dashboard count.

### Cisco Talos
**Role:** Cisco threat intelligence and research ecosystem used by supported Cisco security products and services.

**Typical use:** enrich detection and blocking with threat intelligence.

**Design note:** intelligence is a signal; correlate it with local context and validate high-impact response decisions.

## Campus, branch, and experience

### Catalyst switching and wireless
**Role:** enterprise campus connectivity, access/distribution, VLANs, routing, PoE, wireless and access policy integration.

**Typical use:** reliable LAN/WLAN with segmentation and NAC enforcement at access points.

### Cisco Catalyst Center
**Role:** network management, assurance, automation, and lifecycle capabilities for supported campus environments.

**Typical use:** provision, monitor, troubleshoot, and manage campus infrastructure.

### Cisco Meraki
**Role:** cloud-managed networking and security portfolio for supported switch, wireless, security appliance, and branch deployments.

**Typical use:** simplified multi-site operations and centralized management.

**Design note:** compare operational model, feature depth, scale, and control requirements with Catalyst-based designs.

### Cisco SD-WAN
**Role:** policy-based WAN connectivity and traffic steering across transports and sites.

**Typical use:** resilient branch connectivity, application-aware path selection, and centralized policy.

**Design note:** underlay reachability, overlay routing, segmentation, QoS, and security service insertion require explicit design.

### Cisco ThousandEyes
**Role:** network and application experience visibility across endpoint, network, internet, and cloud paths.

**Typical use:** distinguish enterprise network issues from ISP, SaaS, DNS, or cloud-provider problems.

## Workload, industrial, and emerging security

### Cisco Secure Workload
**Role:** workload visibility and segmentation capabilities for supported environments.

**Typical use:** map workload communication and enforce narrower east-west policy.

### Cisco Cyber Vision / Industrial Threat Defense
**Role:** visibility and security capabilities for industrial/OT assets and traffic.

**Typical use:** discover industrial devices, understand protocols/communications, and support segmentation and monitoring.

**Design note:** OT safety, availability, vendor support, passive monitoring, and change approval are paramount.

### Cisco AI Defense
**Role:** security capabilities for AI application and model interactions, including supported AI risk visibility and guardrails.

**Typical use:** evaluate and protect AI application paths and interactions based on current product capabilities.

**Design note:** establish data classification, model/application ownership, threat model, and policy testing; validate current feature scope.

### Cisco Hypershield and multicloud security capabilities
**Role:** evolving distributed security and workload/cloud protection approaches in Cisco's portfolio.

**Design note:** treat product availability, architecture, integration, and licensing as version-sensitive; consult current official documentation before designing around specific functions.

## Capability-to-control matrix

| Need | Candidate capabilities | Questions to ask |
|---|---|---|
| Identify user/device on LAN | ISE, 802.1X, RADIUS, identity provider | Which EAP method? What is the enforcement point? |
| Strong user verification | Duo / enterprise MFA | Which apps/access paths are covered? |
| Private app access | Secure Access, VPN, ZTNA | App segmentation? Clientless/client? Connector HA? |
| Internet and DNS protection | Umbrella, Secure Access SWG/DNS, firewall | Which traffic is steered and inspected? |
| Perimeter/DMZ policy | Secure Firewall | Routing, HA, NAT, inspection, logging? |
| Endpoint detection/containment | Secure Endpoint, EDR ecosystem | Agent coverage and response approval? |
| Network anomaly detection | Secure Network Analytics, flow telemetry | Visibility and baseline quality? |
| Central correlation and response | XDR, Splunk ES, SOC tooling | Data sources, ownership, playbook permissions? |
| Campus management/assurance | Catalyst Center, Meraki Dashboard | Platform fit, automation scope, operational model? |
| WAN path and user experience | SD-WAN, ThousandEyes | Path visibility, SLA, app criticality? |
| OT/IoT discovery and control | ISE profiling, Cyber Vision, segmentation | Safe passive visibility and asset owner? |

## Official starting points

- [Cisco Security portfolio](https://www.cisco.com/site/us/en/products/security/index.html)
- [Cisco Network Security portfolio](https://www.cisco.com/site/us/en/products/security/network-security/index.html)
- [Cisco Zero Trust architecture](https://www.cisco.com/site/us/en/solutions/security/zero-trust/index.html)
- [Cisco software portfolio](https://www.cisco.com/site/us/en/products/software/index.html)
- [Cisco Secure Firewall](https://www.cisco.com/site/us/en/products/security/firewalls/index.html)
- [Cisco Enterprise Agreement Security Portfolio Guide](https://www.cisco.com/c/en/us/buy/enterprise-agreement/security.html)
