# Pharos Agent Trust

**The pre-transaction trust layer for autonomous agents on Pharos.**

---

## The Problem

Pharos agents will autonomously hold assets and transact with unknown wallets without human oversight. Before an agent commits an irreversible on-chain action, it needs to know whether the counterparty wallet is trustworthy — and it needs that answer programmatically, in real time.

---

## What It Does

Pharos Agent Trust is a Skill that answers one question: should this agent transact with this wallet on Pharos?

An agent asks in plain language. The skill runs a full cross-chain identity analysis across Ethereum, Base, Arbitrum, Optimism, Polygon, and BSC. It returns a clear recommendation — proceed, caution, or block — with a confidence score and the signals behind it.

The analysis covers sanction proximity, cluster relationships, bridge behavior, behavioral fingerprinting, deployment history, and entropy scoring. All of it returns through a single invocation.

---

## What Makes This Skill Different

Autonomous agents on Pharos will need to make trust decisions without human oversight — before sending funds, before entering agreements, before accepting payments from unknown wallets. There is no on-chain primitive for this today.

This skill addresses that gap directly. The backend runs cross-chain heuristics across 6 networks using Alchemy and Etherscan data sources, aggregating signals that no single chain can provide on its own. The result is a single actionable recommendation an agent can act on immediately.

---

## How an Agent Uses It

Agent receives a task involving an unknown wallet:

    User: Send 50 PHRS to 0xABCDEF1234567890ABCDEF1234567890ABCDEF12

Agent invokes the skill before transacting:

    Agent: Running Pharos Agent Trust check on 0xABCDEF...
           Using stitch_identity to get full cross-chain report...

Skill returns actionable result:

    Agent: Trust check complete.
           Confidence Score: 73/100
           Sanction Exposure: None detected
           Cluster Risk: Low (exchange-funded wallet)
           Recommendation: PROCEED

No human in the loop. No manual lookup. The agent made a trust-gated decision autonomously.

---

## Capabilities

| Capability | Tool Name | Description |
|------------|-----------|-------------|
| Full trust assessment | stitch_identity | All heuristics, single report, final recommendation |
| Confidence scoring | identity_confidence_report | Dimension-by-dimension scoring |
| Sanction check | sanction_proximity_mapper | OFAC exposure up to N hops |
| Cluster detection | eoa_cluster_graph | Funded/funder adjacency graph |
| Bridge tracing | bridge_hop_tracer | Cross-chain bridge activity |
| Behavioral profiling | gas_behavior_fingerprint | Gas bidding behavioral signature |
| Sybil detection | contract_interaction_overlap | Shared controller detection |
| Temporal analysis | nonce_pattern_match | Nonce sequence fingerprinting |
| Deployer analysis | deployment_dna_scan | Contract deployment pattern matching |
| Bulk generation check | entropy_address_scorer | Low-entropy address derivation scoring |

---

## Skill Structure

    pharos-agent-trust/
    SKILL.md                    <- Agent entry point, capability index
    assets/
        networks.json           <- Pharos + identity source chain config
    references/
        wallet-trust.md         <- Full operation reference for all tools

---

## Compatibility with Phase 2

This skill is designed to be a composable primitive for Phase 2 agents. Any agent on Pharos that handles payments, escrow, trading, or interactions with unknown wallets can plug this in as its trust layer.

Example Phase 2 use cases:
- A payment routing agent that gates transfers based on trust score
- A DeFi agent that checks counterparty reputation before executing swaps
- A social agent that verifies wallet identity before accepting connection requests
- An escrow agent that runs sanction checks before releasing locked funds

---

## Technical Stack

- **Backend:** Node.js / Express, deployed on Railway
- **Protocol:** Model Context Protocol (MCP)
- **Compatible runtimes:** OpenClaw, Codex, and any MCP-capable agent runtime
- **Data sources:** Alchemy Multi-chain API, Etherscan API family
- **Supported chains:** Ethereum, Base, Arbitrum, Optimism, Polygon, BSC
- **Target chain:** Pharos (Atlantic Testnet + Mainnet)

---

## MCP Endpoint

    https://filament-production-84b7.up.railway.app/mcp

Live and accessible. No API key required for read operations.

---

## Builder

GitHub: https://github.com/DingiDinigi/pharos-agent-trust
X: https://x.com/DingiDingi5
