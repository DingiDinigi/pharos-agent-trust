# Pharos Agent Trust Skill

> **Skill ID:** pharos-agent-trust
> **Version:** 1.0.0
> **License:** MIT-0
> **MCP Endpoint:** https://filament-production-84b7.up.railway.app/mcp
> **Compatible Runtimes:** OpenClaw, Codex, and any MCP-compatible agent runtime

---

## What This Skill Does

Pharos is being built as the financial Layer 1 for AI agents — agents that will autonomously hold assets, send transactions, and interact with unknown counterparties on-chain. But agents have a critical blind spot: they cannot tell if the wallet they are about to transact with is trustworthy.

This skill solves that problem.

**Pharos Agent Trust** is a cross-chain wallet intelligence skill that gives any agent on Pharos the ability to run a full trust assessment on any EVM wallet address before executing a transaction. It aggregates behavioral signals across Ethereum, Base, Arbitrum, Optimism, Polygon, and BSC — then returns a confidence-scored identity report the agent can act on.

---

## Prerequisites

- An MCP-compatible agent runtime (OpenClaw, Codex, or any client that supports the MCP protocol)
- No private key required — all operations are read-only
- No Foundry installation required — this skill communicates over HTTP/MCP, not CLI
- Internet access to reach the skill endpoint

---

## Network Configuration

This skill operates cross-chain. It reads identity signals from the following networks to inform trust decisions on Pharos:

| Network | Role |
|---------|------|
| Ethereum | Primary identity anchor, funding source |
| Base | Agent activity patterns |
| Arbitrum | DeFi behavior fingerprinting |
| Optimism | Cross-chain bridge behavior |
| Polygon | High-frequency activity signals |
| BSC | Additional cluster detection |
| **Pharos** | **Target chain — where agents transact** |

---

## Capability Index

| User Need | Capability | Detailed Instructions |
|-----------|------------|-----------------------|
| Check if a wallet is safe to transact with / Is this wallet trustworthy / Should I send funds to this address | stitch_identity — full cross-chain trust assessment | references/wallet-trust.md#stitch-identity |
| Get a trust score / Score this address / How risky is this wallet | identity_confidence_report — structured confidence scoring | references/wallet-trust.md#identity-confidence-report |
| Check if a wallet is linked to sanctioned addresses / Sanction check / OFAC exposure | sanction_proximity_mapper — sanction graph proximity | references/wallet-trust.md#sanction-proximity |
| Find wallets funded from the same source / Cluster this address / Related wallets | eoa_cluster_graph — funder/funded adjacency graph | references/wallet-trust.md#eoa-cluster |
| Trace bridge activity / Cross-chain bridge hops / Follow this wallet across chains | bridge_hop_tracer — bridge interaction tracing | references/wallet-trust.md#bridge-hop-tracer |
| Check gas bidding behavior / Behavioral fingerprint / How does this wallet behave | gas_behavior_fingerprint — behavioral signature profiling | references/wallet-trust.md#gas-fingerprint |
| Check if two wallets are the same entity / Are these wallets linked / Same actor | contract_interaction_overlap — shared contract interaction scoring | references/wallet-trust.md#contract-overlap |
| Check nonce patterns / Transaction sequencing / Temporal fingerprint | nonce_pattern_match — nonce sequence comparison | references/wallet-trust.md#nonce-pattern |
| Check deployment patterns / Smart contract deployer identity | deployment_dna_scan — contract deployment DNA matching | references/wallet-trust.md#deployment-dna |
| Check wallet entropy / Is this a derived wallet / Low entropy address | entropy_address_scorer — address derivation entropy scoring | references/wallet-trust.md#entropy-scorer |

---

## General Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| MCP connection refused | Endpoint unreachable | Verify https://filament-production-84b7.up.railway.app/mcp is accessible |
| Tool not found | Wrong tool name | Check tool names exactly as listed in the Capability Index |
| Invalid address format | Malformed wallet address | Address must be 0x + 40 hex characters (42 chars total) |
| No data returned | Wallet has no on-chain history | Address may be new or inactive — treat as unknown, not trusted |
| Rate limit | Too many requests | Add a short delay between sequential trust checks |

---

## Security Reminders

- This skill performs read-only analysis. It never sends transactions or requires private keys.
- Trust scores are probabilistic, not deterministic. Always combine with other signals for high-value transactions.
- A high trust score does not guarantee safety. A low score does not guarantee malice.
- Results reflect on-chain history. A wallet with no history will always return low confidence — this is expected behavior, not an error.

---

## Installation

Place the skill folder in your agent runtime skills directory, or install via npx:

npx skills add https://github.com/DingiDinigi/pharos-agent-trust

Compatible with any MCP-capable agent runtime.
