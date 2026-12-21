<div align="center">

ARPEX — The Agentic Kernel

Agentic Runtime for Policy, Execution & Exchange  
The single-binary, deterministic backbone of the Agentic AI Global Economy — powered by Cicada (4096 B O_DIRECT)

[!Website](https://arpex.one)
[!Docs](https://arpex.dev)
[!Studio](https://arpex.app)
[!Built with Zig](#)
[!Zero C Deps](#)

</div>

---

Linux is the Hardware Kernel for silicon. LLMs and VLAs provide probabilistic reasoning.  
ARPEX is The Agentic Kernel in between — built on Michael Stonebraker's Stateful OS physics so autonomous AI agents can remember, obey typed domain ontologies and hard bytecode laws, reason over 3D physical space, fork reality before acting, and clear financial value with 0.00 drift.

```text
+------------------------------------------------------------------------+
|  Reasoning Models (LLMs / VLAs)   — Probabilistic Intelligence         |
+------------------------------------------------------------------------+
|  ARPEX — The Agentic Kernel       — Policy · Execution · Exchange      |
|  [Operational Ontology · 3D Spatial Kinematics · Cicada 4KB O_DIRECT]  |
|  [3.87–4.52 MiB Pure Zig · Zero C / External Dependencies]             |
+------------------------------------------------------------------------+
|  Hardware Kernel (Linux / macOS)  — Silicon (CPU · RAM · Disk · NIC)   |
+------------------------------------------------------------------------+
```

---

One Atomic 4 KB Kernel Boundary (AR · P · E · X)

Why glued-together 7-service stacks (Postgres + PostGIS + Vector DB + Temporal + PII Proxy + LangGraph + Ledger) fail under autonomous AI — and what ARPEX unifies inside Cicada:

| Pillar | Kernel Primitives |
| :--- | :--- |
| AR — Agentic Runtime | 256 B disk-hibernating BEAM actors (1.12 µs wake, survives SIGKILL), 10 ns/hop CSR graph, Hybrid BM25+HNSW retrieval, 4096 B R-Tree & 64-bit DGGS spatial grid, RPO=0 Multi-Raft, 8-tool < 6 KB MCP core. |
| P — Policy & World Model | < 100 ns Operational Data Ontology (ObjectType · LinkType · ActionType), schema-driven pii_fields → mlock/MADV_DONTDUMP TokenVault blind-egress (< 12 µs), < 50 ns ML-DSA-65 signed .cart InvariantVM packs, WGS-84 3D geofences, UCANs. |
| E — Execution | Kinetic ActionType FSMs with all-or-nothing AtomicActionEffects, 5.33 ns CowSandbox speculative reality forks, blast-radius diff previews, Green/Amber/Red human quorum gates, one-click compensating rewind & hardware kill-switch. |
| X — Exchange | Exact-integer zero-sum double-entry ledger (0.00 drift), anti-spoofing 3D SpatialEscrowContract touchdown settlement, ML-DSA-65 bilateral netting, nanocent .cart royalties, Geo-CRDT swarm handoffs, and EU AI Act / GDPR / SOX audit proofs. |

---

60-Second Proof

```python
import arpex

with arpex.open("corridor.arpex", ontology="supply_treasury_v1.cart") as kernel: # AR+P: 0.9ms + <100ns Ontology
    actor = kernel.spawn("dock-clearing", budget_usd=100_000, pii_shield=True)   # AR+P: 256B Actor + TokenVault

    with actor.fork() as preview:                                                # E: 5.33ns CowSandbox Fork
        plan = preview.think("Verify SHP-991 for Acme (SSN 123-45-6789)")        # P: pii_fields stripped in mlock
        touchdown = preview.verify_geofence("DOCK-SG-04", alt_m=1.2, vel_mps=0.1)# AR+P: 3D WGS-84 Touchdown Proof
        receipt = preview.exec_action("SettleDeliveryEscrow", usd=75_000,        # E+X: Kinetic Action +
                                      proof=touchdown, require_quorum=2)         #      Zero-Sum Atomic Commit
        preview.commit()                                                         # AR+E+X: 0.00 Drift + WORM

    kernel.rewind(receipt)                                                       # E+X: One-click compensating Undo
```

```bash
arpex init --policy=strict                     # 0.9 ms: creates corridor.arpex + .mcp.json (8-tool <6KB)
arpex explain SettleDeliveryEscrow --usd=75000 # <1 µs: Ontology FSM + RED tier + blast-radius diff preview
arpex studio                                   # Launches 4-Screen Mission Control (Ontology · Actors · Rewind · Ledger)
```

---

Official Ecosystem & Namespaces

| Surface | Canonical Link |
| :--- | :--- |
| Flagship & Category Manifesto | arpex.one |
| Developer Docs, Benchmarks & Research | arpex.dev |
| Hosted 4-Screen Studio | arpex.app |
| Cloud Mesh & .cart Registry | arpex.cloud |
| SDK Packages | PyPI: pip install arpex · npm: npm i arpex · Rust: cargo add arpex |
