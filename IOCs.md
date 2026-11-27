# Indicators of Compromise (IOCs)

## Malicious Smart Contracts & Operator Addresses (Public)

| Type | Indicator | Role / Description |
| :--- | :--- | :--- |
| **Smart Contract** | `TLFvM1aWLyFzZTQEstke4FSsQyLESZ9h7s` | Malicious `VerifyAccount` drainer contract exploiting TRC-20 `Approve` allowances |
| **Contract Method** | `Verify20` | Method invoked to execute unauthorized `transferFrom` drain |
| **Attacker EOA** | `THZqMMQBNT6NzYcTTMMSyq1HN15yBNRWC2` | Operator address triggering the `Verify20` drain transaction |
| **Token Contract** | `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t` | Official Tether USD (TRC-20) contract |

## Transaction Hashes

| Stage | Transaction Hash | Timestamp (UTC) |
| :--- | :--- | :--- |
| **Initial Drain (Hop 0 -> Hop 1)** | `b054d835b652dd3dabae4962d5e045939d4da8decfe2777ca9e7338c81aa0709` | `2026-11-20 13:26:21` |
| **Consolidation (Hop 1 -> Hop 2)** | `11eac15ad2b27ed7bba3831715699f52352d233707a47c960dd257cc1596c20f` | `2026-11-21 17:34:45` |

## Redacted Infrastructure (Active Investigation)

* **Intermediate Aggregator (Hop 1):** `TBwBUB4... [Full address withheld pending LE freeze]`
* **Destination Sink Wallet (Hop 2):** `TCdMDax... [Full address withheld pending LE freeze — 22,667.32 USDT / 0 TRX]`
