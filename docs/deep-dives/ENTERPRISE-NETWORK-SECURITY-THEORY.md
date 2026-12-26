# Enterprise Network Security Theory: Small Topics Explained

## PKI and certificates
A certificate binds a public key to an identity through a CA signature. A relying party validates the chain to a trusted root, validity dates, subject/SAN, key usage/EKU, revocation status where checked, and proof that the peer holds the private key. A certificate is not secret; its private key is.

### EAP-TLS flow
```mermaid
sequenceDiagram
 participant C as Supplicant
 participant N as Switch/AP
 participant R as RADIUS/ISE
 C->>N: EAPOL start / identity exchange
 N->>R: RADIUS carries EAP messages
 R->>C: Server certificate and TLS handshake
 C->>C: Validate trust, name, time and purpose
 C->>R: Client certificate + proof of private-key possession
 R->>R: Validate chain, identity and policy
 R-->>N: Access-Accept with authorization attributes
 N-->>C: Controlled access
```
Common failures: expired cert, missing intermediate, wrong SAN, untrusted CA, client lacks private key, revocation endpoint unavailable, clock skew, wrong EAP method or identity mapping. Debug each layer; do not turn off validation as a shortcut.

## Email authentication: SPF, DKIM and DMARC
- **SPF:** domain publishes which sending hosts are authorized for a mail envelope identity. Forwarding and DNS lookup limits complicate deployment.
- **DKIM:** sender signs selected headers/body with a domain key; receiver checks signature against DNS public key.
- **DMARC:** evaluates alignment between visible From domain and SPF/DKIM authenticated domain; publishes receiver policy and aggregate reporting destination.
Start with monitoring policy, analyze legitimate sources and reports, remediate, then move to quarantine/reject under an owned rollout plan. These mechanisms reduce spoofing but do not prove a message is harmless.

## VXLAN and BGP EVPN
VXLAN encapsulates an Ethernet frame in UDP/IP to extend Layer-2 segments over a routed IP fabric. The VNI is 24 bits. VTEPs encapsulate/decapsulate. BGP EVPN distributes MAC/IP reachability and related control-plane information, reducing dependence on flood-and-learn behavior.

### Small topics
- Underlay: IP reachability between VTEPs; troubleshoot first.
- Overlay: tenant/segment traffic carried across underlay.
- VNI: identifies a VXLAN segment.
- VTEP: tunnel endpoint doing encapsulation.
- EVPN route types: different advertisements carry MAC, IP, prefix and multihoming information; learn them from the platform's supported design guide.
- MTU: encapsulation adds overhead; underlay must carry the full packet or fragmentation/blackholing may occur.
- Anycast gateway, symmetric/asymmetric IRB, route targets and BGP policy are design-specific topics.

## IPv6 security
IPv6 has its own neighbor discovery, router advertisements, DHCPv6 options, extension headers and ICMPv6 dependencies. It is not secured by IPv4 ACLs. Learn RA Guard, DHCPv6 Guard, ND inspection where supported, IPv6 ACLs, management-plane filtering and required ICMPv6. Blocking all ICMPv6 can break path MTU discovery and neighbor functions. Inventory IPv6 even if deployment is considered “disabled.”

## Wireless security
- WPA2/WPA3-Enterprise commonly uses 802.1X and centralized identity policy.
- WPA3-Personal uses SAE rather than the WPA2-PSK handshake model.
- Enhanced Open (OWE) encrypts open wireless sessions but does not authenticate a user as a trusted corporate identity.
- RF design, rogue AP detection, guest isolation, management frame protection, certificate trust and roaming all affect security and user experience.

## API security
Authentication asks who is calling; authorization asks whether that caller can perform this action on this exact object. Test object-level authorization (IDOR/BOLA), role boundaries, tenant isolation, input/schema validation, rate limiting, replay, token expiry/scopes, secrets handling, error leakage, audit logs and business logic. Never log tokens or sensitive payloads. Network firewall reachability does not replace application authorization.

## QoS
QoS classifies and marks traffic, then queues/schedules/drops it during congestion. Classification should be trusted at appropriate boundaries; DSCP can be remarked. Queueing matters where a bottleneck exists. Voice/video care about delay, jitter and loss; QoS does not add bandwidth or fix an undersized link. Learn class maps, policy maps, shaping vs policing, congestion avoidance, priority queue limits and end-to-end trust boundaries.

## Frameworks and governance
NIST CSF 2.0 organizes outcomes as Govern, Identify, Protect, Detect, Respond and Recover. ISO/IEC 27001 is an information security management system standard. Frameworks guide risk ownership and evidence; they do not configure devices automatically. Indian organizations should have legal/compliance owners assess current DPDP Act rules and CERT-In directions for applicability, deadlines and evidence handling.

## Additional theory topics
- **Control plane:** routing/STP/neighbor protocols; protect CPU and protocol adjacencies.
- **Data plane:** packet forwarding; ACLs, QoS, hardware tables and path symmetry matter.
- **Management plane:** SSH/API/SNMP/config access; isolate and harden.
- **East-west vs north-south:** internal workload traffic vs ingress/egress; both require policy and telemetry.
- **VRF:** separate routing tables; not complete security unless route leaking and enforcement are controlled.
- **Microsegmentation:** policy near workload identity; dependency discovery and operational ownership are critical.
- **Zero Trust:** resource access is explicit, least privilege and context-aware; it is an architecture strategy, not one appliance.
- **RPO/RTO:** maximum acceptable data loss window vs target recovery duration; measured in restore drills.
- **MTTD/MTTR:** detection and response/recovery time metrics; define clock start/stop and severity consistently.
