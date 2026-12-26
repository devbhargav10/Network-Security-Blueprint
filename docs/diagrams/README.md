# Network and Security Diagrams

Diagrams use Mermaid and describe logical flows. They are not exact rack, interface, routing, or vendor deployment diagrams.

## Enterprise control loop

```mermaid
flowchart LR
  Discover[Discover assets and traffic] --> Identify[Identify user and device]
  Identify --> Assess[Assess posture and context]
  Assess --> Authorize[Authorize least privilege]
  Authorize --> Enforce[Enforce at network / app edge]
  Enforce --> Observe[Collect endpoint, identity and network telemetry]
  Observe --> Detect[Detect suspicious activity]
  Detect --> Respond[Investigate and contain]
  Respond --> Recover[Restore and validate]
  Recover --> Improve[Improve policy and design]
  Improve --> Discover
```

## Campus access decision

```mermaid
sequenceDiagram
  participant Device
  participant Switch as Switch / AP
  participant NAC as Cisco ISE / RADIUS
  participant Directory
  participant Policy as Enforcement
  Device->>Switch: Connect and start 802.1X
  Switch->>NAC: RADIUS request
  NAC->>Directory: Resolve identity and attributes
  Directory-->>NAC: Identity context
  NAC->>NAC: Evaluate policy / profile / posture
  NAC-->>Switch: Accept, reject, or restricted authorization
  Switch->>Policy: Apply supported role, VLAN, ACL or SGT
  Policy-->>Device: Access according to assigned policy
```

## Remote private application path

```mermaid
flowchart LR
  User[Remote user] --> Client[Secure Client / browser path]
  Client --> Identity[Identity + MFA + context]
  Identity --> Policy[Access policy]
  Policy --> Edge[Secure Access edge / VPN gateway]
  Edge --> Connector[Private app connector or routed path]
  Connector --> App[Approved private application]
  Edge --> Logs[Security telemetry]
  Identity --> Logs
  Policy --> Logs
  Logs --> SOC[SOC / SIEM / XDR]
```

## Security event response

```mermaid
sequenceDiagram
  participant Source as Endpoint / Network / Identity
  participant Analytics as SIEM / XDR
  participant Analyst as SOC analyst
  participant Control as Enforcement control
  participant User as User / service owner
  Source->>Analytics: Detection and context
  Analytics->>Analyst: Alert / correlated case
  Analyst->>Analyst: Validate, scope, severity
  Analyst->>Control: Approved isolate / block / revoke action
  Control-->>Analyst: Action status
  Analyst->>User: Notify and coordinate recovery
  User-->>Analyst: Business validation
  Analyst->>Analytics: Close case and record lessons
```

## Diagram standards

- Show direction of flow and trust boundary.
- Label protocols or decision signals only when meaningful.
- Distinguish identity/policy control plane from user data plane.
- Show telemetry and response feedback, not just prevention.
- Use logical names unless a verified product deployment requires a specific component.
