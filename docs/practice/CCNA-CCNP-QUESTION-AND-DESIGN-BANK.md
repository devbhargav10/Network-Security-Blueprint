# CCNA–CCNP Practice and Design Bank

Answer out loud, draw the path, state assumptions, show verification commands, and explain trade-offs. Short answer keys are included; expand each into a lab report.

## Switching
1. Why can an Ethernet loop persist? Ethernet frames lack an IP TTL; loops can multiply broadcasts and MAC instability. STP prevents loops by selecting a loop-free topology.
2. What does BPDU Guard do? It err-disables an edge port receiving a BPDU; recovery should be controlled.
3. Native VLAN mismatch? Untagged traffic can be assigned to different VLANs; causes security and connectivity issues.
4. LACP active/passive? Negotiates; passive/passive generally does not. Verify bundle consistency.
5. Why does a port-channel need consistent member configuration? Hashing across mismatched paths can cause forwarding inconsistency and protocol errors.
6. Root bridge choice? Lowest bridge ID (priority then MAC); deliberately place root near traffic and design redundancy.
7. PortFast on an uplink? Unsafe unless it is truly an edge; may bypass expected topology convergence behavior.

## Routing
8. OSPF neighbor stuck EXSTART/EXCHANGE? Check MTU, duplicate router IDs, network type, ACL/protocol 89, timers and database mismatch.
9. Longest prefix vs administrative distance? Longest prefix chooses among matching routes during forwarding; route source preference/AD helps choose a route for the same prefix in the RIB (vendor-specific details apply).
10. OSPF LSA/LSDB/SPF? LSAs describe topology/reachability; LSDB stores area topology; SPF computes paths. Learn area scope and route types.
11. BGP session up but route absent? Check AF activation, route origination, import/export policy, next-hop reachability, RIB policy, prefix limits and route validity.
12. Why filter eBGP? Prevent route leaks, protect policy and control advertised reachability.
13. HSRP preempt? Allows higher-priority router to regain active role; confirm tracking and failback won't cause instability.
14. Redistribution risk? Feedback loops, metric translation, route leaks and loss of path information; use tags/filters and explicit boundaries.
15. ECMP? Multiple equal-cost paths; consider hashing, per-flow behavior, asymmetry and stateful firewall impact.

## Identity and NAC
16. Authentication vs authorization? Identity proof vs permitted access.
17. Why is MAB weak? MAC address is an identifier that can be spoofed, not cryptographic identity.
18. What is EAP-TLS? EAP method using TLS and certificates for mutual authentication; certificate lifecycle and trust are core dependencies.
19. CoA? RADIUS Change of Authorization can update an active session; verify device support, shared secret, reachability and operational behavior.
20. TACACS+ vs RADIUS? TACACS+ commonly supports device-admin command authorization/accounting; RADIUS commonly supports network access authentication/authorization. Validate actual feature use.
21. Monitor mode? Collects authentication outcomes while access remains permissive/monitoring, depending on platform; useful migration stage but creates exposure.
22. EAP-TLS fails sitewide: check CA/chain/expiry, server cert selection, client trust, clock, directory, PSN and network path.

## Security architecture
23. IDS vs IPS? Detection/alerting vs inline prevention; implementations may combine capabilities.
24. Why selective TLS decryption? Privacy/legal scope, pinned apps, certificate issues, capacity, sensitive traffic and trust boundaries.
25. What must DLP see to inspect web upload? Relevant data path and often decrypted content; endpoint and cloud controls may provide other visibility.
26. ZTNA vs VPN? App/resource-specific authorization vs broader network connectivity; implementation details vary.
27. Why immutable backups? Restrict attacker ability to alter/delete recovery copies; still test restoration and protect credentials.
28. SIEM vs XDR? Broad log collection/correlation vs integrated telemetry/detection/response emphasis; product scope overlaps.
29. Why segment IoT? Reduce reachable attack surface and lateral movement; permit only documented flows.
30. Why firewall rules need owner and expiry? Business intent changes; stale permissions accumulate and exceptions become permanent.

## Enterprise / CCNP-level design prompts
31. Two sites run OSPF and BGP with redistribution. Draw boundaries, define route policy, prevent feedback, explain failure behavior and prove no default-route leak.
32. A branch has dual WAN and SaaS breakout. Define app SLA, inspection path, DNS, failover, identity policy, logging and user experience measures.
33. A VXLAN EVPN fabric has intermittent host reachability. Troubleshoot underlay, VTEP reachability, VLAN/VNI mapping, EVPN routes, MAC/IP learning, MTU and endpoint gateway.
34. A firewall HA pair fails over but sessions drop. Discuss state sync, asymmetric routing, link/route monitoring, NAT state, failover design and acceptable recovery.
35. 802.1X rollout impacts phones/printers. Build staged policy, profiling/MAB exception, voice VLAN, fallback behavior, owner inventory, monitoring and rollback.
36. SIEM alert volume overwhelms analysts. Prioritize assets, normalize fields, baseline, tune thresholds, define owners, add response context and measure precision/coverage.
37. OT network requires visibility with no disruption. Choose passive sensors, safe SPAN/TAP, inventory, owner and safety boundary; avoid active scan/blocking without approval.
38. Customer asks “install a firewall.” Ask business objective, assets, traffic flows, threat model, throughput/TLS, availability, compliance, operations, budget and success criteria.

## Presales / POC
39. What makes a good POC? Agreed test cases, baseline, success threshold, representative data/users, failure cases, owner, time limit and exit/rollback plan.
40. How size ISE? Concurrent active endpoint scale, authentication/session patterns, services, sites, redundancy, latency, integrations and peak events—not just total inventory count.
41. Customer has non-Cisco switches: can ISE work? Standards-based RADIUS often can; validate vendor support, attributes, CoA, dACL/SGT feature gaps and test matrix.
42. How present trade-offs? State assumptions, options, risk, operational complexity, cost/license, measurable benefit and recommendation.

## Lab evidence template
- Objective and topology
- Address/VLAN/VRF plan
- Expected control-plane state
- Allowed and denied test cases
- Commands and actual outputs
- Failure injection and root cause
- Security/availability trade-offs
- Rollback steps
- Cisco source/version reviewed
- What remains untested
