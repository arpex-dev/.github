# Arpex (`ARPX`)

**The Embeddable Edge-to-Cloud Agentic Resource Planning & Execution (`ARPX`) Engine for Autonomous Companies.**

[![npm @arpex.dev/sdk](https://img.shields.io/npm/v/@arpex.dev/sdk?label=%40arpex.dev%2Fsdk&color=0A0A0A)](https://www.npmjs.com/package/@arpex.dev/sdk)
[![PyPI arpex](https://img.shields.io/pypi/v/arpex?label=pypi%3A%20arpex&color=0A0A0A)](https://pypi.org/project/arpex/)
[![Hex.pm arpex](https://img.shields.io/hexpm/v/arpex?label=hex%3A%20arpex&color=0A0A0A)](https://hex.pm/packages/arpex)
[![Crates.io arpex](https://img.shields.io/crates/v/arpex?label=crates.io%3A%20arpex&color=0A0A0A)](https://crates.io/crates/arpex)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

---

### Quick Start (3 Seconds, Zero Docker Required)

```bash
# TypeScript / Node.js
npm create arpex@latest   # or: npm install @arpex.dev/sdk

# Python (LangGraph, CrewAI, AutoGen)
pip install arpex

# Elixir / BEAM (OTP Distributed Actors)
# mix.exs -> {:arpex, "~> 0.0.1"}

# Rust (High-Assurance Systems & Tokio)
cargo add arpex
```

```typescript
import { Arpex } from '@arpex.dev/sdk'

// 1. Boots in-process in <5ms on Laptop or Edge (backed by local MandateDB)
export const arpex = await Arpex.open({
  mandate: './company.mandate',
  storage: 'file://./local-edge.arpex',
  cloudMesh: 'wss://mesh.arpex.cloud/v1/tenant_main',
  escalationConsole: 'https://arpex.app/approve',
})

// 2. Wake deterministic BEAM Entity-Actor (308B memory, 12us wake latency)
const customer = arpex.entity('customer:8841')

// 3. PLAN: Fork a 0.2ms Copy-On-Write sandbox to simulate agent actions safely
const plan = await customer.plan(async (sandbox) => {
  await sandbox.ledger.issueCredit({ amount: 450_00, currency: 'USD' })
  await sandbox.contracts.extendSubscription({ months: 3 })
})

// 4. EXECUTE: Enforce Mandate invariants & commit atomically from Edge to Cloud
if (plan.mandateVerified && plan.projectedMargin > 0.65) {
  const receipt = await plan.execute()
}
```

---

### How `Arpex` Works: The Two-Phase `ARPX` Loop

```text
+-------------------------------------------------------------------------------------+
|          THE "ARPX" ENGINE LOOP: PLAN IN COPY-ON-WRITE -> EXECUTE IN LEDGER         |
+-------------------------------------------------------------------------------------+
|                                                                                     |
|   PHASE 1: AGENTIC RESOURCE PLANNING (`arpex.plan()` — Zero-Risk CoW Sandbox)       |
|   +-----------------------------------------------------------------------------+   |
|   | 1. Agent proposes a multi-step resource, contract, or capital plan.         |   |
|   | 2. Engine forks state in `0.2ms` via Copy-On-Write (`fork()`)—or spawns     |   |
|   |    100 parallel simulation branches (`fork(100)`) to rank optimal outcomes. |   |
|   | 3. PII is masked via the Redaction Lens; zero real external APIs are hit.   |   |
|   +-----------------------------------------------------------------------------+   |
|                                          |                                          |
|                                          v                                          |
|   THE MANDATE AIRLOCK (`mandate.yaml` — Open-Source Apache 2.0 Policy Gate)         |
|   +-----------------------------------------------------------------------------+   |
|   | * Verifies accounting invariant (`Debits == Credits`) & Mandate budget caps.|   |
|   | * Auto-approves in-bounds plans OR routes out-of-bounds plans to `arpex.app`|   |
|   |   for 1-tap hardware Passkey signing by the human founder.                  |   |
|   +-----------------------------------------------------------------------------+   |
|                                          |                                          |
|                                          v                                          |
|   PHASE 2: AGENTIC RESOURCE EXECUTION (`plan.execute()` — Atomic Finality)          |
|   +-----------------------------------------------------------------------------+   |
|   | 4. Commits ACID double-entry transfer + state mutation inside `MandateDB`.  |   |
|   | 5. Wakes 308-byte BEAM Entity-Actor in `12us` to dispatch external side     |   |
|   |    effects with deterministic idempotency keys (`AP2` / Stripe / AWS).      |   |
|   | 6. Replicates signed delta from Edge node to `mesh.arpex.cloud`.            |   |
|   +-----------------------------------------------------------------------------+   |
|                                                                                     |
+-------------------------------------------------------------------------------------+
```

---

### Official `Arpex` Ecosystem

| Platform | URL / Package | Purpose |
| :--- | :--- | :--- |
| **Developer Hub & Docs** | [https://arpex.dev](https://arpex.dev) | SDK documentation, CLI, and `<45MB` embeddable runtime |
| **Executive Manifesto** | [https://arpex.one](https://arpex.one) | *One Founder. One Mandate. $1T Autonomous Execution.* |
| **Managed Cloud Mesh** | [https://arpex.cloud](https://arpex.cloud) | Multi-region Edge-to-Cloud Actor & Raft ledger sync |
| **Founder Cockpit** | [https://arpex.app](https://arpex.app) | Real-time GAAP balance sheet & 1-tap Passkey approval HUD |
| **Research & Benchmarks** | [https://arpex.tech](https://arpex.tech) | Systems engineering, Jepsen proofs, and `MandateDB` internals |
| **Flagship Monorepo** | [`arpex-dev/arpex`](https://github.com/arpex-dev/arpex) | Apache 2.0 SDKs, CLI, `create-arpex`, and Mandate Airlock |
| **npm Registry (TypeScript)** | [`@arpex.dev/sdk`](https://www.npmjs.com/package/@arpex.dev/sdk) | Official TypeScript SDK & CLI (`npm i @arpex.dev/sdk`) |
| **PyPI (Python)** | [`arpex`](https://pypi.org/project/arpex/) | Official Python SDK for AI Agents (`pip install arpex`) |
| **Hex.pm (Elixir / BEAM)** | [`arpex`](https://hex.pm/packages/arpex) | BEAM Entity-Actor runtime package (`{:arpex, "~> 0.0.1"}`) |
| **Crates.io (Rust)** | [`arpex`](https://crates.io/crates/arpex) | High-assurance safe Rust SDK (`cargo add arpex`) |
