# Network Automation Practical Guide

## Why automate?
Automation reduces repetitive drift and makes changes repeatable, but it can multiply mistakes. Start read-only, build inventory and validation, then use staged change automation with approval and rollback.

## Core vocabulary
- **Source of truth:** approved inventory/config intent, not a random spreadsheet copy.
- **Idempotency:** running the same task twice converges on the same desired state.
- **Drift:** actual device state differs from approved intent.
- **API:** contract for software interaction; authenticate, validate, handle pagination and rate limits.
- **YANG:** data modeling language; describes structured configuration/state.
- **NETCONF/RESTCONF:** protocols for accessing modeled network data; support varies by platform.
- **CI pipeline:** lint, test, review, lab, pilot, deploy and monitor.
- **Secret management:** credentials are injected securely; never hardcoded or committed.

## Python + Netmiko read-only backup
```python
from getpass import getpass
from pathlib import Path
from netmiko import ConnectHandler

password = getpass("Device password: ")
Path("backups").mkdir(exist_ok=True)
for host in ["192.0.2.11", "192.0.2.12"]:
    device = {
        "device_type": "cisco_ios", "host": host,
        "username": "netops", "password": password,
        "conn_timeout": 10, "auth_timeout": 10,
    }
    with ConnectHandler(**device) as conn:
        output = conn.send_command("show running-config")
        Path("backups", f"{host}.cfg").write_text(output, encoding="utf-8")
```
Treat backups as secrets: configs can expose usernames, SNMP communities, topology and sensitive settings. Encrypt storage, restrict access and keep files out of Git.

## RESTCONF read example
```bash
curl --fail --silent --show-error --user netops \\
  --cacert ./trusted-ca.pem \\
  -H 'Accept: application/yang-data+json' \\
  https://192.0.2.11/restconf/data/ietf-interfaces:interfaces
```
Use proper certificate validation, least-privilege account, timeouts, structured error handling and approved secret injection. Do not disable TLS verification in production.

## Ansible IOS XE configuration (change-capable)
```yaml
- name: Enforce approved NTP configuration
  hosts: switches
  gather_facts: false
  tasks:
    - name: Configure NTP server
      cisco.ios.ios_config:
        lines:
          - ntp server 192.0.2.10
        save_when: modified
```
Run syntax checks, inventory validation and check/diff mode where supported before applying. Review diffs, restrict target groups, capture pre/post state and test rollback.

## ISE ERS API pattern
A read-only ERS query typically needs ERS enabled, a dedicated account, TLS trust, pagination, timeout, response validation and audit. API response shapes differ by version. Test against current Cisco ISE ERS documentation; never embed credentials in source.

## Safe pipeline
```mermaid
flowchart LR
 I[Intent / ticket] --> G[Git change]
 G --> L[Lint and schema checks]
 L --> U[Unit / mocked API tests]
 U --> R[Peer + security review]
 R --> LAB[Lab topology test]
 LAB --> P[Pilot group]
 P --> V{Health and policy tests pass?}
 V -- Yes --> D[Approved staged rollout]
 V -- No --> RB[Rollback and incident record]
 D --> M[Monitor / drift check]
 M --> G
```

## Required safeguards
- Read-only discovery first; classify every task by impact.
- Explicit target allowlist and maintenance window.
- Diff preview, peer review, approval and backup.
- Idempotent tasks and safe retries; never assume timeout means failure.
- Rate limits, concurrency caps and device health checks.
- Stop-on-failure for dependent changes; avoid global parallel blast radius.
- Secrets from approved vault/environment; redact logs.
- Post-change tests include both positive and negative access tests.
- Rollback tested in lab and documented per platform.

## Exercises
1. Parse show outputs into inventory without changing devices.
2. Detect config drift and produce a report only.
3. Build a VLAN change with pre-check, diff, pilot and rollback.
4. Query ISE endpoint data with pagination and TLS validation.
5. Use a mocked RESTCONF endpoint to test errors, timeout and retry.
6. Add CI checks that reject secrets, malformed YAML and unapproved target groups.
