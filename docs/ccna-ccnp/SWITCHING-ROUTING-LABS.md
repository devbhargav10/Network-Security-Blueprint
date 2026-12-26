# CCNA / CCNP Switching and Routing Lab Workbook

## Safety and setup

Use Packet Tracer, CML, a network simulator, or equipment you own/are authorized to administer. Cisco commands vary by model and release. Keep console access, backups, and rollback; do not experiment on production networks.

Each exercise should include a diagram, address plan, configs, verification, failure injection, recovery, and a short explanation.

## Lab 1 — VLANs and trunking (CCNA)
**Objective:** isolate departments and carry selected VLANs across a switch link.

Tasks:
- Create user, voice, server, guest and management VLANs.
- Configure access ports and a trunk with an explicit allowed-VLAN list.
- Verify MAC learning and VLAN membership.
- Test same-VLAN communication and expected inter-VLAN isolation.
- Introduce a native/allowed VLAN mismatch in simulation and diagnose it.

Verification concepts: interface mode, trunk status, VLAN table, MAC table, logs, endpoint addressing.

## Lab 2 — STP and loop prevention (CCNA → CCNP)
**Objective:** build a redundant Layer 2 topology without forwarding loops.

Tasks:
- Select a root bridge intentionally and explain path costs.
- Add redundant links and observe blocking/alternate behavior.
- Configure edge-port protections where appropriate.
- Simulate an edge BPDU event and describe expected protective action.
- Document convergence and topology-change effects.

Verification concepts: root ID, port roles/states, topology changes, edge guard status.

## Lab 3 — EtherChannel with LACP (CCNA)
**Objective:** aggregate parallel links and understand member consistency.

Tasks:
- Build a two-link logical bundle using LACP in a simulator.
- Verify logical and physical state.
- Test a member failure and observe remaining capacity/path behavior.
- Introduce a configuration mismatch and diagnose why bundling fails.

## Lab 4 — Inter-VLAN routing and ACL (CCNA)
**Objective:** route between user/server VLANs while restricting access.

Tasks:
- Configure routed SVIs or router-on-a-stick in lab.
- Build a flow matrix: user-to-app HTTPS allowed; user-to-server management denied; guest-to-internal denied.
- Apply ordered ACLs with explicit scope.
- Test permitted and denied flows, including return traffic.
- Explain where a stateful firewall would be more appropriate.

## Lab 5 — OSPF single area and failure (CCNA)
**Objective:** learn adjacency and route exchange.

Tasks:
- Configure a small routed topology and advertise selected networks.
- Verify neighbor state and learned routes.
- Shut one lab link and observe reconvergence.
- Break one adjacency condition (area, authentication, MTU, timer or subnet) and identify evidence.
- Restore and record convergence.

## Lab 6 — OSPF multi-area design (CCNP)
**Objective:** understand area boundaries and summarization.

Tasks:
- Create a backbone and non-backbone area topology.
- Identify ABR roles and expected LSDB boundaries.
- Design summarization and explain tradeoffs.
- Compare route table and topology visibility.
- Test a boundary failure and document expected impact.

## Lab 7 — BGP policy basics (CCNP)
**Objective:** learn route advertisement and policy behavior in an isolated lab.

Tasks:
- Build a small multi-AS topology.
- Establish eBGP sessions and advertise lab prefixes.
- Use prefix filtering and a route-policy mechanism supported by the chosen image.
- Explain AS-path loop prevention and next-hop requirements.
- Test a route rejection and a path preference change.

Do not use this lab to alter real Internet routing or production peering.

## Lab 8 — VRF segmentation (CCNP)
**Objective:** separate routing domains and intentionally control inter-VRF flows.

Tasks:
- Create user, server, and guest VRFs in a supported lab platform.
- Verify routes remain isolated.
- Define an explicit controlled inter-VRF service path.
- Test that no unapproved route or traffic leaks between VRFs.
- Explain why VRF alone is not a firewall.

## Lab 9 — First-hop redundancy and tracking
**Objective:** provide resilient default gateway service.

Tasks:
- Configure a supported gateway redundancy protocol in lab.
- Verify active/standby roles and virtual gateway.
- Simulate uplink or tracked path failure.
- Observe role change and endpoint impact.
- Document timers, preemption behavior, and operational risk.

## Lab 10 — DHCP relay, DNS, and NAT
**Objective:** follow endpoint service path from address assignment to internet access.

Tasks:
- Configure DHCP scopes and relay/helper for multiple subnets.
- Validate DNS resolution independently from IP reachability.
- Configure lab NAT/PAT for an outbound path.
- Test translation, return traffic, and log interpretation.
- Identify how NAT affects troubleshooting and visibility.

## Lab 11 — QoS and congestion concepts
**Objective:** design a policy around business traffic, not arbitrary markings.

Tasks:
- Classify voice, interactive business apps, bulk transfer, and best-effort traffic in a lab/simulator.
- Define trust boundaries and marking policy.
- Demonstrate queueing/shaping/policing concepts where supported.
- Compare behavior under congestion.
- Record that QoS manages contention but cannot create capacity.

## Lab 12 — Network assurance and flow telemetry
**Objective:** collect useful evidence and detect deviations.

Tasks:
- Generate normal sample flows and capture interface/flow/log evidence.
- Build a baseline and a simple alert hypothesis.
- Add a synthetic unexpected connection and assess alert quality.
- Document sampling, blind spots, timestamps, and false-positive risks.

## Lab 13 — 802.1X / RADIUS policy tabletop
**Objective:** map authentication to enforcement.

Tasks:
- Draw supplicant/authenticator/RADIUS roles.
- Create compliant, non-compliant, guest, unknown and IoT policy outcomes.
- Walk through successful and failed authentication evidence.
- Explain authorization attributes and enforcement support.
- Plan resilient RADIUS and safe fallback.

## Lab 14 — Change automation design
**Objective:** plan a safe network configuration workflow.

Tasks:
- Store lab configs in version control.
- Create a structured inventory and intended configuration.
- Generate a diff; run syntax/schema and policy checks.
- Define approval, backup, pre-check, staged rollout, post-check and rollback.
- Demonstrate idempotent intent and secret handling.

## Lab report template

```text
Lab / objective:
Platform / image / version:
Topology:
Addressing and routing:
Security assumptions:
Configuration summary:
Verification commands and output:
Failure injected:
Observed symptoms:
Root cause:
Recovery / rollback:
Lessons and open questions:
```
