# Security posture

- Treat agent archives and scanner imports as untrusted input; preserve payload limits and path traversal defenses.
- API mutations pass the central RBAC gate and remediation allow-list.
- Store queries stay parameterized, and operator actions remain auditable.
- Deployment network policy should restrict raw ingest and administrative API access to intended sources.
