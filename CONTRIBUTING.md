# Contributing to `Arpex` (`github.com/arpex-dev`)

Thank you for contributing to **`Arpex`**—the Embeddable Edge-to-Cloud **Agentic Resource Planning & Execution (`ARPX`)** engine.

## Repository Structure

Our flagship public repository [`arpex-dev/arpex`](https://github.com/arpex-dev/arpex) hosts the **Apache 2.0** open-source layer:

- `packages/sdk` (`@arpex.dev/sdk`): Official TypeScript/JavaScript SDK & Mandate Airlock wrapper
- `packages/cli` (`@arpex.dev/cli`): Official `arpex` CLI (`arpex init`, `arpex plan`, `arpex status`)
- `packages/core` (`@arpex.dev/core`): Low-level runtime & `MandateDB` C-ABI bindings
- `packages/create-arpex` (`create-arpex`): `npm create arpex` project scaffolder
- `packages/arpex-sdk` (`arpex-sdk`): Unscoped SDK alias for `@arpex.dev/sdk`
- `examples/mandate.yaml`: Reference Founder Mandate & AP2 policy definitions

## License

By contributing to any public repository in `github.com/arpex-dev`, you agree that your contributions will be licensed under the **Apache License, Version 2.0**.
