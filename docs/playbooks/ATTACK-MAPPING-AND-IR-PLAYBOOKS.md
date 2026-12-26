# Attack Mapping and Incident Response Playbooks

Use ATT&CK IDs as a common language, not as proof that a control blocks a technique. Map each threat to preventive controls, telemetry, analytic, response owner and test evidence. Validate current technique names/IDs at https://attack.mitre.org/.

## Technique-to-control mapping
| Threat behavior | ATT&CK reference | Prevention / reduction | Detection signal | Response |
|---|---|---|---|
| Phishing | T1566 | Email filtering, user reporting, phishing-resistant MFA | Mail verdict, URL click, sign-in anomaly | Remove mail, revoke sessions, scope affected users |
| Brute force / password spray | T1110 | MFA, rate limits, password hygiene, lockout design | Failed auth pattern across users or one account | Block source carefully, protect account, check successful logins |
| Valid accounts abuse | T1078 | Least privilege, conditional access, admin separation | New device/location, unusual privilege or time | Disable/revoke, investigate tokens and persistence |
| Exploit public app | T1190 | Patch, secure design, WAF/IPS where appropriate | App errors, exploit signatures, abnormal process | Isolate service, preserve logs, patch and validate |
| Command interpreter | T1059 | Application control, least privilege, endpoint hardening | Process lineage, script execution and network activity | Isolate host, capture evidence, remove persistence |
| ARP poisoning | T1557.002 | DAI, DHCP snooping, secure access edge | Switch drops, gateway MAC changes | Identify port/device, contain, verify network integrity |
| Remote services | T1021 | Segmentation, MFA, admin jump hosts | Lateral auth and remote service use | Scope credentials/hosts, restrict paths |
| C2 over application protocol | T1071 | DNS/web controls, egress policy | Beacon patterns, rare domains, proxy/firewall logs | Block validated indicator, isolate, hunt related hosts |
| Exfiltration | T1048 / relevant exfil techniques | Egress control, DLP, least privilege | Upload volume, unusual destinations, sensitive data access | Stop transfer, preserve evidence, assess legal obligations |
| Ransomware impact | T1486 | EDR, segmentation, protected backup, least privilege | Mass file changes, endpoint alerts, backup access | Isolate, protect backup plane, recover cleanly |

## Standard incident lifecycle
1. **Prepare:** asset inventory, contacts, evidence collection, containment authority, legal/privacy paths, tested backups.
2. **Detect and validate:** determine whether event is real, time window, source, identity, host, confidence and business criticality.
3. **Scope:** related accounts, endpoints, network segments, data, cloud resources and persistence.
4. **Contain:** choose reversible action with risk owner; endpoint isolation, account disable/revoke, firewall block, ISE quarantine or segment restriction.
5. **Eradicate:** close root cause, patch/rebuild, remove persistence, rotate exposed secrets and verify clean state.
6. **Recover:** restore in clean environment, validate service/data, monitor recurrence and obtain owner acceptance.
7. **Learn:** timeline, impact, detection gaps, decisions, metrics and corrective action owner/date.

## Playbook: compromised endpoint
**Trigger:** high-confidence EDR alert, confirmed malicious process, or correlated suspicious network behavior.
- Validate host ID, user, alert evidence, time sync and criticality.
- Query firewall, DNS, identity, VPN, ISE and SIEM around the time window.
- Determine if isolation is safe; involve service owner for servers/OT.
- Contain through EDR isolation or network quarantine; block confirmed indicators at enforcement points.
- Scope lateral movement, credential access, persistence and data access.
- Preserve evidence; eradicate/reimage as policy requires; rotate credentials if exposure is plausible.
- Restore, monitor and tune detections.

## Playbook: stolen identity
- Confirm anomalous sign-in and contact user through a trusted channel.
- Disable or restrict account, revoke sessions/tokens, protect recovery channels.
- Inspect MFA device enrollment, mailbox forwarding/rules, OAuth grants, privileged actions and access history.
- Reset credentials and re-enroll strong MFA after verifying identity.
- Check whether attacker accessed data or created persistence; document scope.

## Playbook: ransomware
- Declare incident and activate crisis roles; avoid uncoordinated shutdown that destroys evidence.
- Isolate affected endpoints and segments; protect backup credentials/control plane.
- Identify patient zero, entry vector, spread, privilege escalation and possible exfiltration.
- Preserve logs and samples using approved forensic process.
- Rebuild from trusted images; restore priority services from verified clean backups.
- Validate identity, network, application and data integrity before reconnecting.
- Test backups and improve segmentation, detections and recovery plans.

## Playbook: rogue / unknown device
- Identify switch/AP, port, MAC, DHCP, profiling evidence, physical location and owner.
- Apply pre-defined restricted access—not a guessed broad allow rule.
- Check whether device spoofed an approved identity or reached sensitive destinations.
- Validate inventory/profile, certificate, supplicant and authorization policy.
- Reauthorize only after owner and policy checks; record exception expiry.

## Playbook: ISE / RADIUS outage
- Determine scope: PSN, load balancer, WAN, DNS, directory, certificate, switch config or network path.
- Check RADIUS reachability, latency, shared secret, request attributes, node health and logs.
- Confirm each endpoint class's critical-auth/fail-open/closed behavior.
- Keep emergency access restricted and logged; avoid opening all access to restore convenience.
- Restore service, reauthenticate sessions, validate CoA and review missed/failed auth events.

## Playbook: certificate-driven mass authentication failure
Check expiry and validity dates, chain/intermediate trust, SAN/name, EKU, revocation reachability, time/NTP, client trust stores, server certificate selection and EAP method compatibility. Roll out renewed trust anchors in staged order; avoid disabling certificate validation as a permanent workaround.

## Playbook: data leak / DLP alert
- Validate alert and data classification; preserve event and context.
- Identify source identity, destination, channel, data scope and business purpose.
- Contain transfer where justified; avoid destroying evidence or blocking critical business blindly.
- Consult privacy/legal/compliance owners for notification and retention obligations.
- Rotate exposed secrets, recover data governance and tune false positives.

## Decision flow
```mermaid
flowchart TD
 A[Alert] --> V{Validated?}
 V -- No --> T[Tune / close with evidence]
 V -- Yes --> S[Scope identities, hosts, data]
 S --> C{Critical service or OT?}
 C -- Yes --> O[Owner + incident commander approval]
 C -- No --> R[Approved containment]
 O --> R
 R --> E[Eradicate root cause]
 E --> RC[Recover from trusted state]
 RC --> M[Monitor and document lessons]
```

## Splunk-style examples
Field names/indexes are environment-specific; baseline before thresholds. Avoid alerting solely on volume without context.
```spl
index=<auth> action=failure
| bin _time span=10m
| stats dc(user) as users count by src, _time
| where users > 10
```
Possible password spray: one source, many users.
```spl
index=<auth> action=failure
| bin _time span=10m
| stats count by user, _time
| where count > 20
```
Possible brute force: many failures against one identity.
```spl
index=<firewall> action=blocked
| stats dc(dest) as targets dc(dest_port) as ports by src
| where targets > 50 OR ports > 100
```
Possible scanning; validate scanners, NAT and shared egress identities.

## Playbook quality checklist
Every playbook names trigger, severity, owner, required data, validation steps, containment authority, business-impact checks, evidence handling, recovery criteria, communications, rollback, metric and tabletop/test date.
