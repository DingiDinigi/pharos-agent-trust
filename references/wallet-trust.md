# Pharos Agent Trust — Operation Reference

> MCP Endpoint: https://filament-production-84b7.up.railway.app/mcp
> All operations are read-only. No private key required.

---

## Stitch Identity

### Overview
Runs all available heuristics across supported chains for a given wallet and returns a single confidence-scored identity report. Use this when an agent needs a complete trust picture before transacting with an unknown wallet on Pharos.

### When to Use
- Before sending PHRS or tokens to an unknown wallet
- Before accepting a payment from an unknown counterparty
- Before entering any on-chain agreement with a new address
- As a pre-flight check in any Pharos agent workflow involving unfamiliar wallets

### MCP Tool Name
stitch_identity

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address (0x + 40 hex chars) |
| chains | array | No | Chains to analyze. Defaults to all supported chains |

### Example Invocation
Is 0xABCD... safe to transact with on Pharos?
Run a full trust check on 0xABCD...
Analyze this wallet before I send funds: 0xABCD...

### Output Parsing
| Field | Description |
|-------|-------------|
| confidence_score | 0-100. Higher means more established identity |
| risk_flags | Array of detected risk signals |
| cluster_summary | Related addresses and funding relationships |
| bridge_activity | Cross-chain bridge usage patterns |
| sanction_exposure | Proximity to OFAC-listed addresses |
| behavioral_fingerprint | Gas and nonce behavioral profile |
| recommendation | proceed, caution, or block |

### Error Handling
| Error | Cause | Fix |
|-------|-------|-----|
| address_not_found | No on-chain history | Treat as unverified, apply caution |
| chain_timeout | Chain returned no data | Check chains_analyzed field |
| invalid_address | Malformed address | Must be exactly 42 characters starting with 0x |

### Agent Guidelines
1. Always call stitch_identity first for unknown wallets before any Pharos transaction
2. If recommendation is block, do not proceed
3. If recommendation is caution, surface the risk_flags to the user
4. confidence_score below 20 with no history means new wallet, not necessarily malicious

---

## Identity Confidence Report

### Overview
Returns a structured confidence-scored breakdown of a wallet on-chain identity. More detailed than stitch_identity — useful when an agent needs to explain its trust decision or log it for audit purposes.

### MCP Tool Name
identity_confidence_report

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address |

### Example Invocation
Give me a detailed confidence report on 0xABCD...
Score this wallet and explain why: 0xABCD...

### Output Parsing
| Field | Description |
|-------|-------------|
| overall_score | Aggregate confidence 0-100 |
| dimension_scores | Per-dimension: age, activity, diversity, bridge_usage, cluster_risk |
| top_risk_factors | Highest-weight negative signals |
| top_trust_signals | Highest-weight positive signals |
| data_coverage | Which chains contributed data |

### Agent Guidelines
1. Use this when you need to explain a trust decision, not just make one
2. The dimension_scores breakdown is useful for surfacing to users
3. Log the full report for audit trails on high-value Pharos transactions

---

## Sanction Proximity Mapper

### Overview
Maps the wallet cluster exposure to OFAC-sanctioned addresses up to N hops away. Critical for compliance-sensitive agent workflows on Pharos.

### MCP Tool Name
sanction_proximity_mapper

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address |
| max_hops | integer | No | Maximum hop depth. Default 3, max 5 |

### Example Invocation
Check if 0xABCD... has any sanction exposure
OFAC check on 0xABCD... within 3 hops

### Output Parsing
| Field | Description |
|-------|-------------|
| sanctioned | Boolean — direct sanction match |
| min_hop_distance | Minimum hops to nearest sanctioned address |
| exposure_paths | Paths to sanctioned addresses |
| sanctioned_entities | Named entities if matched to known lists |

### Agent Guidelines
1. If sanctioned is true, do not proceed — surface immediately to user
2. min_hop_distance of 1 or 2 requires elevated caution
3. Hop distance 3+ with no named entities is generally acceptable

---

## EOA Cluster Graph

### Overview
Builds the funded/funder adjacency graph for a wallet and surfaces central addresses. Identifies wallets sharing a common funding source — useful for detecting coordinated behavior or sybil patterns.

### MCP Tool Name
eoa_cluster_graph

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address |

### Example Invocation
Find wallets funded from the same source as 0xABCD...
Cluster analysis for 0xABCD...

### Output Parsing
| Field | Description |
|-------|-------------|
| cluster_size | Number of wallets in the cluster |
| central_addresses | Highest-centrality wallets |
| funding_source | Identified common funder |
| cluster_risk_score | 0-100 risk score for the cluster |

### Agent Guidelines
1. Large clusters from a single anonymous funder are higher risk
2. Exchange-funded wallets are normal — do not penalize

---

## Bridge Hop Tracer

### Overview
Traces bridge interactions across Stargate, Across, Hop, and LayerZero. Builds a cross-chain movement picture for any wallet.

### MCP Tool Name
bridge_hop_tracer

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address |

### Example Invocation
Trace bridge activity for 0xABCD...
What chains has 0xABCD... bridged to?

### Output Parsing
| Field | Description |
|-------|-------------|
| total_bridge_txs | Total bridge transactions found |
| bridges_used | Bridge protocols used |
| chains_touched | All chains the wallet has appeared on |
| bridge_pattern | normal, high_frequency, or evasion_pattern |

### Agent Guidelines
1. evasion_pattern means rapid small-amount multi-hop bridging — elevate risk
2. Zero bridge activity is normal — many wallets never bridge

---

## Gas Behavior Fingerprint

### Overview
Profiles gas bidding behavior across chains to produce a behavioral signature. Consistent patterns indicate a known operator. Highly erratic patterns are flagged.

### MCP Tool Name
gas_behavior_fingerprint

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address |

### Example Invocation
Profile the gas behavior of 0xABCD...
Behavioral fingerprint for 0xABCD...

### Output Parsing
| Field | Description |
|-------|-------------|
| gas_profile | Summary of typical gas usage patterns |
| consistency_score | 0-100 — how consistent the behavior is |
| known_pattern_match | Whether pattern matches a known entity type |
| anomaly_flags | Unusual gas behaviors detected |

---

## Contract Interaction Overlap

### Overview
Scores the overlap between two wallets based on obscure contracts both have interacted with. High overlap on non-mainstream contracts strongly suggests the same controller.

### MCP Tool Name
contract_interaction_overlap

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_a | string | Yes | First EVM wallet address |
| address_b | string | Yes | Second EVM wallet address |

### Example Invocation
Are 0xAAAA... and 0xBBBB... the same entity?
Check if these two wallets are controlled by the same person

### Output Parsing
| Field | Description |
|-------|-------------|
| overlap_score | 0-100 — likelihood of shared controller |
| shared_contracts | Contracts both wallets have interacted with |
| confidence | low, medium, or high |

### Agent Guidelines
1. Scores above 70 indicate very likely same controller
2. Shared mainstream contracts like Uniswap do not count toward score

---

## Nonce Pattern Match

### Overview
Compares per-chain nonce sequences to score temporal fingerprint similarity. Used to detect coordinated multi-wallet operations.

### MCP Tool Name
nonce_pattern_match

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address |

### Example Invocation
Check nonce patterns for 0xABCD...

### Output Parsing
| Field | Description |
|-------|-------------|
| nonce_profile | Summary of nonce progression patterns |
| regularity_score | 0-100 — how automated the pattern appears |
| pattern_type | human, bot, or scripted_human |

---

## Deployment DNA Scan

### Overview
Extracts and matches cross-chain deployment DNA — bytecode patterns and deployment sequences. Identifies whether a deployer is linked to known malicious factories or rug-pull patterns.

### MCP Tool Name
deployment_dna_scan

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address (should be a contract deployer) |

### Example Invocation
Scan the deployment history of 0xABCD...
Check if this deployer is linked to known malicious contracts

### Output Parsing
| Field | Description |
|-------|-------------|
| contracts_deployed | Number of contracts deployed across all chains |
| dna_matches | Matches against known deployment patterns |
| risk_classification | clean, suspicious, or malicious |
| known_associations | Named projects if matched |

---

## Entropy Address Scorer

### Overview
Scores addresses for low-entropy derivation patterns — identifying wallets likely generated in bulk from a single seed or script. Low-entropy wallets in a cluster are a strong signal of sybil activity.

### MCP Tool Name
entropy_address_scorer

### Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | EVM wallet address |

### Example Invocation
Check if this wallet was generated in bulk: 0xABCD...
Entropy score for 0xABCD...

### Output Parsing
| Field | Description |
|-------|-------------|
| entropy_score | 0-100 — higher means more organic generation |
| bulk_generated | Boolean — true if low-entropy pattern detected |
| derivation_pattern | Detected derivation method if identifiable |

### Agent Guidelines
1. bulk_generated true is a strong sybil signal — elevate risk
2. Combine with cluster graph results for confirmation
3. Hardware wallet addresses have distinctive but non-suspicious patterns
