# Contributing

## Documentation principles

- Explain the problem and security outcome before naming a product.
- Keep HLD (logical architecture, boundaries, requirements) separate from LLD (components, policy, interfaces, failure behavior, tests).
- Label assumptions, illustrative examples, and version-sensitive product details.
- Prefer official vendor documentation for product behavior and link to the source.
- Do not publish secrets, customer details, real IPs, credentials, certificates, or sensitive network diagrams.
- Labs must be defensive, scoped, reversible, and safe for isolated or explicitly authorized environments.

## Mermaid diagrams

- Use Mermaid fenced blocks.
- Show flow direction, trust boundaries, policy decisions, enforcement points, and telemetry where relevant.
- Keep diagrams logical unless implementation details are verified.
- Validate syntax and explain acronyms in accompanying text.

## Lab format

Each lab should include objective, authorized scope, prerequisites, topology, risk controls, steps, expected and observed results, evidence, cleanup/rollback, and lessons.

## Pull request checklist

- [ ] Links work and headings are clear
- [ ] Product/version claims have authoritative references
- [ ] No sensitive information or secrets
- [ ] Diagram labels and flow directions are understandable
- [ ] Lab safety and authorization are explicit
- [ ] HLD/LLD boundaries remain clear
