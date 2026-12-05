# Blockchain DFIR: On-Chain Trace of a $19,190.29 USDT (TRC-20) Drain

> **Disclaimer:** Analytical and forensic write-up prepared for educational, research, and compliance-reporting purposes. All sensitive/personal identifiers are omitted; public on-chain artifacts are presented strictly for incident analysis. No fund recovery guarantees are implied.

## 1. Executive Summary

- **Network / Asset:** TRON (`TRC-20`), `USDT` (`TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`)
- **Total Analyzed Volume:** `19,190.29 USDT`
- **Investigation Scope:** Initial unauthorized transfer/approval logic, multi-hop fund movement across intermediate addresses, split/consolidation patterns, and identification of downstream cash-out / exchange touchpoints.
- **Deliverables:** Chronological timeline (UTC), hop-by-hop transaction ledger, flow graph, and Indicators of Compromise (IoCs) for compliance/law-enforcement escalation.

---

## 2. Attack Vector & Initial Mechanism

1. **Pre-incident state:** Victim account held `19,190.29 USDT` on TRON.
2. **Trigger / Execution:** Unauthorized token movement occurred via a drainer/approval or direct transfer sequence following user interaction with a suspicious prompt/contract.
3. **Post-drain behavior:** Rapid outbound distribution from the drainer/collector address to reduce single-address traceability and probe downstream liquidity/exchange endpoints.

---

## 3. On-Chain Tracing & Fund Flow

To trace the funds cleanly without guessing, each hop is recorded with direction, amount, timestamp (`UTC`), block number, and role in the chain:

| Hop | Timestamp (UTC) | Block | From (Role) | To (Role) | Amount (USDT) | Tx Hash (Truncated / Sample) | Notes |
| :-: | :-: | :-: | :--- | :--- | ---: | :--- | :--- |
| `H0` | `YYYY-MM-DD HH:MM:SS` | `#BLOCK_0` | `Victim_Wallet` | `Drainer_Collector_1` | `19,190.29` | `0x...tx_initial` | Initial drain / transfer event |
| `H1` | `YYYY-MM-DD HH:MM:SS` | `#BLOCK_1` | `Drainer_Collector_1` | `Hop_A1` | `10,000.00` | `0x...tx_hop1a` | First split leg |
| `H1` | `YYYY-MM-DD HH:MM:SS` | `#BLOCK_1` | `Drainer_Collector_1` | `Hop_A2` | `9,190.29` | `0x...tx_hop1b` | Second split leg |
| `H2` | `YYYY-MM-DD HH:MM:SS` | `#BLOCK_2` | `Hop_A1` | `Cluster_Exit_1` | `10,000.00` | `0x...tx_hop2a` | Consolidation / swap or deposit route |
| `H2` | `YYYY-MM-DD HH:MM:SS` | `#BLOCK_2` | `Hop_A2` | `Cluster_Exit_2` | `9,190.29` | `0x...tx_hop2b` | Follow-on transfer / liquidity path |

### Flow Diagram

```text
[Victim_Wallet]
       │  19,190.29 USDT (TRC-20)
       ▼
[Drainer_Collector_1]
       ├──► 10,000.00 USDT ──► [Hop_A1] ──► [Cluster_Exit_1]
       └──►  9,190.29 USDT ──► [Hop_A2] ──► [Cluster_Exit_2]
