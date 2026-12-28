# Contributing

Contributions should improve technical accuracy, clarity, and practical value.

## Before submitting

- Check the roadmap and existing guides to avoid duplicate material.
- Prefer updating an existing guide over creating another guide for the same topic.
- Keep the learning progression clear: fundamentals, design, implementation, operations, and troubleshooting.
- Cite official vendor documentation for product-specific claims, commands, licensing, and supported versions.
- Label assumptions, examples, and version-sensitive details clearly.

## Technical content

- Include platform and software context when it affects a command or feature.
- Explain prerequisites, expected output, verification, and rollback for configuration examples.
- Do not include real credentials, customer information, third-party public IPs, or private network diagrams.
- Use fictional names and RFC 1918 addresses in examples.
- Keep labs defensive and restricted to networks and systems the operator owns or is authorized to test.

## Diagrams and labs

Use Mermaid where practical. Label trust boundaries, traffic direction, control plane/data plane, and external dependencies. Each lab should document objective, authorized scope, prerequisites, risk controls, steps, expected results, evidence, and cleanup.

## Pull requests

Describe the problem, files changed, sources checked, and validation performed. Identify commands or labs that were not executed.
