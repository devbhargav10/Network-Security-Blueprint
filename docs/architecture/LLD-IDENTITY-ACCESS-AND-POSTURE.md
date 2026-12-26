# Low-Level Design (LLD): Identity, Access, and Endpoint Posture

## 1. Purpose and boundary

Translate the HLD's identity-aware access flow into logical components, policy decisions, interfaces, state transitions, logging, failure handling, and test cases.

This is a vendor-aware conceptual LLD. Exact Cisco ISE menus, releases, licenses, protocol options, and supported integrations must be checked against the deployed release's official configuration guides.

## 2. Components

| Component | Responsibility | Interfaces / signals |
|---|---|---|
| Endpoint supplicant | Initiates wired/wireless authentication | EAPOL, EAP methods, certificate or user credentials |
| Access switch/AP | Authenticator and policy enforcement point | 802.1X, RADIUS, VLAN/ACL/SGT or supported authorization attributes |
| Cisco ISE / NAC | Policy evaluation, profiling, guest/BYOD, posture integration | RADIUS, identity stores, policy services, admin/monitoring interfaces |
| Identity provider | User identity, group and MFA context | SAML/OIDC/LDAP or supported integration |
| Endpoint posture agent | Reports device health/compliance where deployed | Vendor-supported posture channel |
| Policy enforcement | Applies access result | Role, VLAN, ACL, SGT, downloadable ACL or other supported control |
| Logging/SIEM | Correlates decision and activity | Syslog, APIs, events, normalized identity/device/session IDs |
| Help desk/SOC | Exception, remediation, incident handling | Ticketing, runbooks, approved response actions |

## 3. Authentication and authorization sequence

```mermaid
sequenceDiagram
  autonumber
  participant E as Endpoint
  participant A as Switch/AP
  participant I as Cisco ISE / RADIUS
  participant D as Identity Directory
  participant P as Posture/Profiling
  participant X as Enforcement
  participant L as Logging/SIEM
  E->>A: Link up / associate
  A->>E: 802.1X EAP request
  E->>A: EAP response
  A->>I: RADIUS Access-Request (EAP payload)
  I->>D: Resolve identity/group (as configured)
  D-->>I: Identity attributes
  I->>P: Evaluate device/profile/posture context
  P-->>I: Known type / compliant / unknown / unhealthy
  I->>I: Match policy and select authorization result
  I-->>A: Access-Accept / Reject + supported authorization attributes
  A->>X: Apply role, segment, ACL or other policy
  I->>L: Record authentication and authorization decision
  A-->>E: Network access or restricted outcome
```

## 4. Policy inputs and outputs

### Inputs
- Identity: user, machine, group, authentication method, certificate state
- Device: MAC/device identity, profile confidence, ownership, managed status
- Context: location, access type, time, risk, requested resource
- Posture: supported agent assessment, compliance state, remediation state
- Operational state: authentication service availability, policy version, exception validity

### Outputs
- Permit with defined role/segment and permitted destinations
- Restricted access for remediation or onboarding
- Guest/Internet-only access
- Deny with reason and actionable log
- Quarantine/isolation, only where enforcement support and response policy are verified

**Rule design:** define priority, match conditions, result, owner, rationale, exception expiry, test evidence, and rollback. Keep catch-all outcomes explicit and reviewable.

## 5. Example policy matrix

| User/device | Authentication | Posture/profile | Result (illustrative) |
|---|---|---|---|
| Employee + managed laptop | Valid machine/user identity | Compliant | Corporate role; least-privilege access |
| Employee + unhealthy laptop | Valid identity | Non-compliant | Remediation role; limited required services |
| Contractor + personal device | Approved guest/BYOD flow | Unknown/limited assurance | App-specific or restricted access |
| Visitor | Guest workflow | Guest device | Internet-only segment |
| Camera/printer | Device-specific identity or approved profiling | Expected profile | IoT role; allow-listed services |
| Unknown endpoint | No trusted identity/profile | Unknown | Restricted onboarding or deny |
| Admin workstation | Strong identity + MFA/privileged policy | Managed and compliant | Dedicated management access only |

These outcomes are examples, not a default configuration. Local policy, product support, and business exceptions determine final behavior.

## 6. Logical state model

```mermaid
stateDiagram-v2
  [*] --> Disconnected
  Disconnected --> Authenticating: Link / association
  Authenticating --> Identified: Authentication succeeds
  Authenticating --> Rejected: Authentication fails
  Identified --> Assessing: Profile / posture evaluation
  Assessing --> Compliant: Meets policy
  Assessing --> Remediation: Unhealthy or incomplete
  Assessing --> Restricted: Unknown / low assurance
  Compliant --> Authorized: Apply access result
  Remediation --> Restricted: Remediation role applied
  Restricted --> Assessing: Recheck / remediation complete
  Authorized --> Reauth: Session timer / change / CoA
  Reauth --> Authenticating
  Rejected --> Authenticating: Retry / corrected credentials
  Authorized --> Disconnected: Link down / session end
  Restricted --> Disconnected: Link down / session end
```

## 7. Operational dependencies

- DNS and time synchronization for identity, certificates, logs, and integrations
- PKI trust chain, certificate enrollment, expiry monitoring, and revocation behavior
- Reachability between access devices and RADIUS/NAC nodes
- Directory/identity provider health and attribute consistency
- Network device shared secrets and secure management
- Correct endpoint supplicant configuration and supported EAP methods
- Posture agent compatibility, update channel, and remediation services
- Policy enforcement support for VLAN, ACL, SGT, CoA, or other selected mechanism

## 8. Failure behavior

| Failure | User symptom | Safe design response |
|---|---|---|
| RADIUS/NAC unreachable | Authentication timeout | Resilient nodes; explicit critical-access/fail-open-or-closed policy per device class |
| Certificate expired/untrusted | EAP-TLS failure | Certificate diagnostics, renewal path, restricted fallback only if approved |
| Directory unavailable | Group/identity lookup failure | Defined cached/alternate behavior; avoid silently granting broad access |
| Posture agent missing | Unknown/unhealthy result | Restricted onboarding/remediation and support process |
| Incorrect profile | Wrong role or quarantine | Profile evidence, confidence threshold, exception audit, staged change |
| CoA not supported/reachable | Access state does not update | Verify device support, session attributes, and RADIUS dynamic authorization path |
| Logging pipeline down | Reduced visibility | Local buffering/alerting, retention plan, restore and reconciliation |

## 9. Test plan

- Valid user and managed compliant device
- Valid user but non-compliant device
- Invalid credentials / invalid machine certificate
- Guest and contractor onboarding
- Known IoT profile and unknown device
- Authentication timeout and redundant node failover
- Policy precedence and explicit default rule
- Reauthentication, session termination, and supported CoA behavior
- Posture remediation and reassessment
- Logging correlation from endpoint session to NAC decision to enforcement
- Recovery and rollback of a policy change

## 10. Logging fields to correlate

Capture where supported and lawful: event timestamp, endpoint/session ID, user or machine identity, switch/AP, port/SSID, authentication method, policy/rule, profile/posture result, assigned role/segment, failure reason, RADIUS transaction/session identifiers, and response action. Minimize sensitive data and align retention with policy.

## 11. LLD review checklist

- [ ] Components and responsibility boundaries agreed
- [ ] Supported authentication methods and certificate requirements documented
- [ ] Policy conditions, precedence, and explicit outcomes reviewed
- [ ] Enforcement attributes verified on actual switch/AP platform and software
- [ ] Exception ownership and expiration defined
- [ ] Fail-open/fail-closed behavior approved per device category
- [ ] Test cases and expected logs prepared
- [ ] Change, rollback, and support runbooks ready
