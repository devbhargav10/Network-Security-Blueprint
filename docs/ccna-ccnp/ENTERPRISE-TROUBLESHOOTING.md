# Enterprise Troubleshooting Scenarios — CCNA to CCNP

## Evidence-first fault isolation

For every scenario, capture the symptom, scope, timeline, expected path, actual path, relevant state/logs, a hypothesis, one test, result, next hypothesis, fix, verification, and rollback. Never change several controls at once without a reason.

## Scenario 1 — VLAN client cannot reach gateway
Check physical link, access VLAN, trunk allowed VLANs, native VLAN consistency, STP state, MAC learning, SVI status, endpoint subnet/gateway, ARP, and ACL. Distinguish Layer 2 adjacency from Layer 3 reachability.

## Scenario 2 — Trunk is up but a VLAN is missing
Check both ends' trunk state and allowed VLAN list, VLAN existence, pruning/negotiation behavior, native VLAN mismatch, and spanning-tree forwarding state. Verify with platform-appropriate show commands and endpoint tests.

## Scenario 3 — EtherChannel does not bundle
Check protocol mode, member speed/duplex, trunk/access mode, allowed/native VLANs, channel-group consistency, LACP state, and physical errors. A port-channel interface being present does not prove all members are active.

## Scenario 4 — OSPF neighbors stuck
Review interface and IP subnet, area, network type, hello/dead timers, authentication, MTU, router ID uniqueness, passive interface, ACLs, multicast reachability and logs. Use the neighbor state to narrow the fault rather than blindly resetting the process.

## Scenario 5 — OSPF adjacency formed but expected route absent
Check advertisement, area/LSA scope, filtering, summarization, route type, route preference, next hop, and routing table. Verify both control-plane LSDB and installed route.

## Scenario 6 — BGP established but prefix not installed
Check address-family activation, received/advertised route policy, prefix list, route validity, next-hop resolution, best-path attributes, RIB failure, and FIB programming. Neighbor up is only one condition.

## Scenario 7 — BGP route leak or unexpected path
Review import/export policy, route maps/prefix lists, communities, local preference, AS path, route reflectors, redistribution, and route tags. Use explicit route policy and prefix limits; avoid ad hoc broad acceptance.

## Scenario 8 — Gateway failover causes user disruption
Check redundancy protocol state, peer reachability, tracking, preemption, timers, ARP/ND refresh, upstream routing, asymmetric path, and application session behavior. Test actual service recovery, not just control-plane role change.

## Scenario 9 — DHCP works in one VLAN only
Check scope, relay/helper address, server route back, ACL/UDP handling, SVI, VLAN and relay source interface. Verify lease process and server logs; do not assume DHCP broadcast crosses a router.

## Scenario 10 — DNS failure mistaken for network outage
Compare direct IP path with hostname path; inspect resolver configuration, search suffix, cache, TTL, record type, split DNS, upstream resolver, DNS policy, and application TLS hostname expectations.

## Scenario 11 — NAT works outbound but inbound service fails
Check translation type, inside/outside direction, static mapping, ACL/firewall, route, return path, port, DNS, and whether the service is listening. NAT does not automatically authorize traffic.

## Scenario 12 — MTU black hole
Look for small packets succeeding while larger flows or TLS sessions stall. Review interface MTU, tunnel/overlay overhead, fragmentation behavior, PMTUD, ICMP filtering, MSS clamping, and path consistency. Confirm with approved packet tests.

## Scenario 13 — QoS policy not producing expected result
Check classification, trust boundary, marking rewrite, policy attachment direction, queue counters, congestion point, hardware support, and end-to-end consistency. A policy configured at one hop may not govern the actual bottleneck.

## Scenario 14 — 802.1X authenticates but endpoint gets wrong access
Compare identity attributes, matched policy, profiling/posture, returned authorization attributes, switch/AP feature support, VLAN/ACL/SGT mapping, session state and supported CoA. Verify actual enforcement, not just ISE's result.

## Scenario 15 — SD-WAN application uses poor path
Check underlay reachability, tunnel/control state, SLA probe target, loss/latency/jitter, application classification, path policy, local breakout, QoS, MTU, DNS and provider telemetry. Compare control-plane health with real application performance.

## Scenario 16 — Telemetry gaps hide an incident
Check collector reachability, source configuration, sampling, parser, clock/time zone, retention, licensing/limits, dropped events, identity enrichment and data latency. Document the visibility gap and add an alert for source silence.

## Troubleshooting decision flow

```mermaid
flowchart TD
  S[Service or connectivity symptom] --> Scope[Scope, impact, time and recent changes]
  Scope --> Path[Draw expected packet / identity path]
  Path --> L1[Check link, interface and physical state]
  L1 --> L2[Check VLAN, STP, MAC and gateway]
  L2 --> L3[Check address, ARP/ND, route, MTU and return path]
  L3 --> Policy[Check ACL, firewall, VRF, NAT and segmentation]
  Policy --> Identity[Check 802.1X, RADIUS, identity and posture]
  Identity --> Services[Check DHCP, DNS, TLS and application]
  Services --> Telemetry[Correlate logs, counters and flow data]
  Telemetry --> Fix[One controlled change with rollback]
  Fix --> Verify[Validate expected and denied flows]
  Verify --> Close[Document cause, impact and prevention]
```

## Official Cisco support resources

- [Cisco Technical Support and product documentation](https://www.cisco.com/c/en/us/support/index.html)
- [Cisco IOS/IOS XE documentation and support](https://www.cisco.com/c/en/us/support/ios-nx-os-software/ios-software/tsd-products-support-series-home.html)
- [Cisco Enterprise Design Zone](https://www.cisco.com/c/en/us/solutions/enterprise-networks/enterprise-design-zone.html)
- [Cisco Learning Network](https://learningnetwork.cisco.com/)
