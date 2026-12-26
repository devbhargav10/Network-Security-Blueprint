# Cisco Security and Enterprise Networking Product Deep Dives

This is a capability and architecture guide, not a feature/license promise. Cisco portfolio names, packaging, supported integrations and UI change; validate each design against the release-specific configuration guide, compatibility matrix, data sheet and licensing terms.

## Cisco Identity Services Engine (ISE)
**Role:** policy engine for network access and device administration. It commonly integrates with switches/WLCs as RADIUS, identity stores, certificate infrastructure, endpoint profiling, posture systems and TrustSec.

### RADIUS request path
```mermaid
flowchart TD
 E[Endpoint supplicant] --> A[Switch or AP authenticator]
 A -->|RADIUS Access-Request| I[ISE Policy Service Node]
 I --> P[Policy set match]
 P --> AU[Authentication: method, identity source, allowed protocol]
 AU --> EX[Exception / authorization conditions]
 EX --> AZ[Authorization rule: first matching rule]
 AZ --> R[Result: VLAN, dACL, SGT, redirect, session attributes]
 R --> A
 A --> E
```

**Small topics to master:** supplicant vs authenticator vs authentication server; EAP vs EAP method; RADIUS Access-Request/Accept/Reject/Challenge; identity source sequence; certificate trust; policy set conditions; authentication rules; authorization first-match logic; authorization profile; VLAN vs downloadable ACL vs SGT; profiling confidence; MAB limitations; guest portal; posture/remediation; CoA; TACACS+ command sets/accounting; node personas; distributed deployment; certificates; backups; patching; logging and failover.

### Design examples
| Device / user | Authentication | Authorization intent | Caveat |
|---|---|---|---|
| Managed laptop | EAP-TLS | Corporate role, least privilege | Certificate lifecycle and machine/user identity |
| Printer | MAB or supported device method | Print services only | MAC spoofable; isolate and monitor |
| Guest | Guest portal / approved flow | Internet-only | Guest sponsor, expiry and privacy |
| Unknown endpoint | Limited identity/profiling | Registration or restricted zone | Avoid broad access based on uncertain profile |
| Unhealthy endpoint | Identity + posture context | Remediation destinations only | Validate posture freshness and exceptions |
| Network administrator | TACACS+ | Role and command authorization | Break-glass and accounting availability |

### Operational readiness
Monitor certificate expiry, authentication latency/failures, node health, replication, identity-store reachability and RADIUS timeouts. Back up configuration and certificates/keys through approved secure procedures. Rehearse node loss, WAN loss, directory outage, expired client/server cert and CoA failure.

## Cisco Secure Firewall
**Role:** network boundary and segmentation enforcement with stateful policy and, where licensed/configured, application, intrusion and malware inspection.

**Architecture choices:** routed vs transparent; single appliance vs HA; management placement; inside/outside/DMZ zones; asymmetric path risks; NAT; remote-access/site-to-site VPN; selective TLS inspection; event forwarding; capacity and failover.

**Rule anatomy:** owner and business purpose, source/destination identity, zone, protocol/application, ports, schedule, action, inspection policy, logging, hit count, ticket, review/expiry. Prefer narrow rules and explicit deny/logging strategy. Shadowed, stale, broad-any and undocumented rules create operational risk.

**Inspection trade-offs:** decrypt only where authorized and technically viable; account for privacy, legal constraints, certificate pinning, sensitive categories, performance and user experience. IPS signatures need tuning and update management; false positives require exception governance.

**Verify:** policy hit counters, connection/event logs, routing/NAT state, HA state, packet capture, threat inspection verdict and application test. Validate both allowed and prohibited flows.

## Cisco Secure Access / SSE / ZTNA
Understand the capability bundle rather than treating it as a magic VPN replacement: secure web gateway, cloud access security broker, firewall-as-a-service, DNS protection, Zero Trust private application access, identity/device context and traffic steering may be relevant depending on service/license.

**Design sequence:** inventory user populations and applications; map identity groups; classify traffic; identify private-app connectors and their placement; choose web/DNS inspection paths; define exceptions; pilot; observe; tune; enforce; monitor; document rollback. App-specific access reduces broad network exposure but must account for legacy protocols, device posture, service accounts and operational break-glass.

## Cisco Duo
MFA and identity-access controls. Plan enrollment, phishing-resistant methods, device trust, policy scope, admin protection, recovery, lost-device workflow, bypass governance and dependency outage behavior. MFA can be defeated by session theft, phishing proxies, recovery abuse or poorly protected enrollment; it is one layer, not proof of trustworthiness.

## Cisco Secure Endpoint
Endpoint protection/detection/response capability. Roll out in audit/observe mode where appropriate, establish compatibility exclusions from vendor guidance, define alert triage, containment permissions and evidence handling. Isolation of servers requires business owner and emergency workflow. A healthy agent is not proof of complete protection.

## Splunk Enterprise Security / Cisco XDR / SOAR
SIEM collects and correlates broad events; XDR emphasizes integrated telemetry and detection/response across connected security domains; SOAR orchestrates approved workflows. Product boundaries overlap and evolve.

A useful detection use case includes: threat hypothesis, required telemetry, field normalization, query/analytic, baseline, threshold, severity, false-positive handling, owner, evidence, response playbook, safe test, metric and tuning cadence. Start with a small set of high-value use cases rather than ingesting everything without ownership.

## Cisco SD-WAN
Application-aware overlay connectivity across transports. Learn control vs data plane, edge onboarding, secure tunnels, route/policy distribution, segmentation/VRF, centralized management, application SLA classes, local breakout, service chaining, underlay dependency and failover. Security question: where is internet-bound traffic inspected and how do branches reach private apps?

## Catalyst Center / SD-Access
Campus management and fabric-based segmentation/automation. Learn fabric roles, underlay IP reachability, overlay control plane, edge/border/control-plane functions, identity-to-group policy, provisioning and assurance. Decide whether fabric complexity is justified; VLAN/ACL/TrustSec alternatives may satisfy requirements with lower change risk.

## Secure Workload
Workload visibility and microsegmentation. Discover application dependencies over a meaningful business cycle, identify owners, model policy, simulate, enforce in small scopes and continuously validate. Beware hidden backup, monitoring, management, DNS, identity and failover flows.

## Cyber Vision / OT visibility
Industrial asset/protocol visibility and risk context. Passive discovery first; map asset owner and safety criticality; separate IT/OT through an industrial DMZ; never automatically block control traffic without safety and process-owner review. IT patch/scan assumptions may not be safe for OT.

## Product proof-of-concept scorecard
| Criterion | Success measure | Evidence |
|---|---|---|
| Correct user access | All agreed identity cases get intended access | RADIUS/session logs and test matrix |
| Unknown device | Restricted by design | Port/session and flow evidence |
| Failover | Agreed recovery target met | Timestamped outage test |
| Detection | Alert fires for safe simulation | Event, alert and triage record |
| Operations | Admins can troubleshoot and rollback | Runbook walkthrough |
| User experience | Latency, login and support within target | Pilot feedback and telemetry |
| Security | No unintended access path | Negative tests and policy review |
