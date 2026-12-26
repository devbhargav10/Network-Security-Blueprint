# Defensive Security Labs

These labs are designed for an isolated home lab, simulator, or organization-approved test environment. Do not scan, intercept, authenticate against, or disrupt networks without explicit authorization.

## Lab workflow

For each lab record: objective, scope, topology, prerequisites, risk, baseline, steps, expected result, observed result, evidence, cleanup/rollback, and lessons.

## Lab 1 — Build a segmented mini-enterprise

**Goal:** practice VLAN/subnet and least-privilege design.

- Create separate user, server, guest, and IoT segments in a simulator or owned lab.
- Define required flows in an access matrix before writing rules.
- Allow only necessary services between zones; guest should not reach internal resources.
- Test positive and negative paths and document logs.
- Review whether management traffic is isolated.

**Success:** expected traffic works, unauthorized cross-zone traffic is denied, and rules have owners and rationale.

## Lab 2 — 802.1X and RADIUS concepts

**Goal:** understand supplicant, authenticator, authentication server, EAP, and authorization.

- Draw the endpoint–switch/AP–RADIUS flow.
- In a lab using supported equipment/software, configure a test SSID or port with 802.1X.
- Observe success, invalid credentials, certificate trust, and timeout cases.
- Compare the authentication result with the enforcement result.
- Avoid testing against production credentials or access infrastructure.

**Success:** explain each protocol participant and identify the evidence needed to diagnose a failed authentication.

## Lab 3 — NAC policy and device posture tabletop

**Goal:** design safe outcomes for compliant, unhealthy, guest, unknown, and IoT endpoints.

- Build a policy matrix with explicit allow, restricted, remediation, or deny outcomes.
- Test rule precedence with synthetic identity/device attributes.
- Include a remediation path and exception expiry.
- Define behavior if posture or identity services are unavailable.

**Success:** no unknown/unhealthy device receives broad access by accidental fallback.

## Lab 4 — Firewall and segmentation review

**Goal:** create and review a least-privilege rule set.

- Document source, destination, service, application, business owner, logging, and expiry.
- Use an offline rule review or lab firewall.
- Identify shadowed, redundant, overly broad, and undocumented rules.
- Test allowed and denied flows and verify logging.

**Success:** each rule has a purpose and test evidence; broad temporary rules have an expiry.

## Lab 5 — Endpoint alert response tabletop

**Goal:** practice alert validation and containment decisions.

- Use synthetic alert data or a vendor training environment.
- Build a timeline from endpoint, identity, email, and network signals.
- Decide whether to isolate endpoint, revoke sessions, block indicators, or escalate.
- Require approval and business impact review before disruptive action.
- Record evidence, recovery criteria, and lessons.

**Success:** actions are justified, auditable, reversible where possible, and coordinated with service owners.

## Lab 6 — Remote access and private app design

**Goal:** compare VPN and ZTNA-style access at a conceptual level.

- Inventory user groups, device assurance, private apps, and app sensitivity.
- Map authentication, MFA, device posture, policy, connector/edge, and app flow.
- Define what is exposed to users and how sessions are logged.
- Test denied identity, unmanaged device, and connector outage cases in a safe lab/tabletop.

**Success:** access is scoped to approved applications rather than granting unnecessary network reach.

## Lab 7 — Telemetry and incident correlation

**Goal:** correlate network, endpoint, and identity signals.

- Use sample logs or generated synthetic events.
- Normalize timestamps, identity, device, IP, hostname, and session fields.
- Create a simple detection hypothesis and test both true-positive and benign cases.
- Document alert severity, evidence, escalation, and retention.

**Success:** analyst can reconstruct a timeline and explain the detection's limitations.

## Lab completion template

```text
Lab:
Objective:
Authorized scope:
Topology / versions:
Prerequisites:
Risk and safeguards:
Baseline:
Steps:
Expected result:
Observed result:
Evidence:
Cleanup / rollback:
Lessons:
Follow-up:
```
