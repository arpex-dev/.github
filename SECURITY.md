# Security Policy

## Reporting a Vulnerability

The `Arpex` team takes cryptographic integrity, Mandate Airlock policy enforcement, and double-entry ledger isolation seriously.

If you discover a security vulnerability in any `@arpex.dev/*` SDK, CLI, or the `Mandate Airlock` policy verifier, please report it privately to:

- **Email:** `security@arpex.dev`
- **Website:** [https://arpex.dev/security](https://arpex.dev/security)

Please do **not** open a public GitHub issue for undisclosed security vulnerabilities. We acknowledge all reports within 24 hours.

## Open-Source Mandate Airlock Auditability

All outer SDK wrappers, PII Redaction Lenses, `mandate.yaml` policy parsers, and hardware enclave signature verifiers in [`arpex-dev/arpex`](https://github.com/arpex-dev/arpex) are 100% open-source under the **Apache 2.0** license so enterprise security teams and CISOs can audit every line of code that touches credentials, policies, or network boundaries.
