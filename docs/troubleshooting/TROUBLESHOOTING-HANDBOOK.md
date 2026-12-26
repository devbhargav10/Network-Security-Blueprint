# Enterprise Network & Security Troubleshooting Handbook

## 1. Troubleshoot from evidence, not assumptions

Use this sequence:

1. **Scope:** one user/device, one VLAN/SSID, one site, one application, or global?
2. **Timeline:** when did it begin; what changed; is it intermittent?
3. **Layer:** physical/link → VLAN/IP → routing/DNS → identity/authentication → authorization/enforcement → application → telemetry.
4. **Compare:** known-good endpoint, port, AP, site, identity, or policy.
5. **Collect evidence:** client output, switch/AP state, RADIUS/NAC logs, firewall logs, DNS, packet capture where authorized, and application logs.
6. **Change one variable:** use approved change process and retain rollback.
7. **Validate:** test expected positive and negative behavior and monitor after the fix.

## 2. Common symptom guide

| Symptom | Likely domains | First checks |
|---|---|---|
| No link / no Wi-Fi association | Physical, PoE, radio, port, AP | Link/LED, cable, port state, AP health, SSID/radio settings |
| Gets APIPA or no address | DHCP, VLAN, relay, scope | Client lease, DHCP scope, helper/relay, VLAN mapping, DHCP logs |
| IP works, name fails | DNS, suffix, resolver, policy | Resolver reachability, lookup result, client DNS settings, DNS security logs |
| Can reach gateway but not app | Routing, ACL, firewall, app | Route, return path, ports, policy logs, service health |
| 802.1X repeatedly prompts | Supplicant, EAP, certificate, RADIUS | EAP method match, trust chain, time, identity, RADIUS logs |
| Authentication succeeds, access wrong | Authorization/enforcement | Matched policy, returned attributes, switch/AP support, VLAN/ACL/SGT application |
| Unknown device placed in wrong role | Profiling/NAC policy | Profile evidence, confidence, rule precedence, endpoint classification |
| Posture never becomes compliant | Agent, update, remediation, policy | Agent version/status, supported OS, remediation reachability, posture logs |
| VPN/ZTNA connects but app unavailable | DNS, route, policy, connector, app | App FQDN resolution, access policy, connector health, ports, app logs |
| Internet access unexpectedly bypasses inspection | Steering, DNS, proxy, tunnel, policy | Client status, route/DNS path, split tunnel, exceptions, enforcement logs |
| Firewall rule appears ineffective | Rule order, zones, NAT, routing, object, HA | Rule hit count, packet path, NAT order, return route, active unit, logs |
| SOC alert lacks context | Telemetry integration/normalization | Source health, timestamps, identity mapping, parser, retention, data latency |

## 3. 802.1X/RADIUS failure triage

```mermaid
flowchart TD
  Start[Endpoint cannot access network] --> Link{Link / association okay?}
  Link -- No --> Physical[Check port, cable, PoE, AP, SSID]
  Link -- Yes --> EAP{EAP exchange starts?}
  EAP -- No --> Supplicant[Check supplicant profile and authenticator config]
  EAP -- Yes --> Radius{RADIUS request reaches NAC?}
  Radius -- No --> Network[Check routing, ACL, server list, shared secret, timeout]
  Radius -- Yes --> Auth{Authentication succeeds?}
  Auth -- No --> Cert[Check credentials, certificate, EAP method, directory]
  Auth -- Yes --> Policy{Correct authorization returned?}
  Policy -- No --> Rule[Check identity attributes, policy order, profile/posture]
  Policy -- Yes --> Apply{Access result applied?}
  Apply -- No --> Enforce[Check VLAN/ACL/SGT support, CoA, session state]
  Apply -- Yes --> IP[Check DHCP, DNS, routing, app policy]
```

## 4. Cisco ISE / NAC evidence checklist

Collect as appropriate:
- Endpoint identity and MAC/device identifier
- Switch/AP, port/SSID, site, timestamp and session ID
- Authentication method and EAP stage
- RADIUS transaction and response
- ISE authentication detail and policy-set/rule matched
- Identity-store result and relevant attributes
- Profile/posture result and confidence/status
- Authorization result and returned attributes
- Enforcement device state and actual assigned role/VLAN/ACL/SGT
- Endpoint supplicant logs and certificate chain

Avoid collecting passwords, private keys, or unnecessary personal information.

## 5. Firewall and secure access checklist

- Confirm the actual traffic path and enforcement point.
- Check source/destination after NAT and route selection.
- Verify policy order, object values, zone/interface, application/service, and rule hit.
- Check return path, DNS, TLS inspection behavior, certificate trust, and exception policy.
- Confirm client/connector/service health and identity context.
- Compare logs across endpoint, edge, firewall, and destination.
- Test failover and avoid broad “allow any” fixes.

## 6. Safe Windows client diagnostics

Use only on your own or authorized endpoint. Commands below inspect local state; they do not bypass access controls.

```powershell
ipconfig /all
ipconfig /displaydns
route print
arp -a
nslookup intranet.example.com
Test-NetConnection intranet.example.com -Port 443
Get-NetAdapter
Get-NetIPConfiguration
```

Cisco CLI commands depend on platform, privilege, and release. Examples commonly used on authorized equipment include:

```text
show interfaces status
show vlan brief
show ip interface brief
show authentication sessions
show access-session
show logging
show ip route
```

Confirm command availability and syntax on the actual platform; some commands are release-specific.

## 7. Change and rollback discipline

- Record current state and configuration backup.
- State hypothesis, exact change, expected result, and rollback.
- Change one control at a time.
- Use a maintenance window and peer review for impactful changes.
- Validate both permitted and denied behavior.
- Monitor authentication failures, latency, dropped sessions, alerts, and help-desk volume.
- Close with root cause, evidence, prevention, and documentation update.

## 8. Escalation packet

Include symptom, impact, scope, timeline, topology/path, recent changes, affected identities/devices, relevant logs, reproduction steps, tested hypotheses, current workaround, business owner, severity, and next safe action.
