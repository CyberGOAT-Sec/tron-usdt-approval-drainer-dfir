# On-Chain DFIR Investigation: TRC-20 USDT Approval Drainer (`VerifyAccount` / `Verify20`)

> **OPSEC / Confidentiality Notice:** Victim address details and active destination sink addresses are partially redacted (`[REDACTED]`) due to an ongoing law enforcement and exchange compliance investigation. Full unredacted indicators will be published upon completion of asset freeze procedures.

---

## Executive Summary

On **November 20, 2026 (13:26:21 UTC)**, an unauthorized transfer of **19,190.29 USDT (TRC-20)** occurred from a non-custodial TRON wallet. 

On-chain forensic analysis confirmed that the victim's private key / seed phrase was **not** compromised. Instead, the attacker exploited a previously granted malicious smart contract token allowance (`Approve`) via the `VerifyAccount` contract (`TLFvM1aWLyFzZTQEstke4FSsQyLESZ9h7s`) calling method `Verify20`. Stolen funds were subsequently routed through a multi-victim aggregator address and consolidated onto an unactivated staging/sink wallet (`0 TRX` balance).

* **Blockchain Network:** TRON (TRC-20)
* **Asset Compromised:** Tether USD (`USDT`, Contract: `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t`)
* **Loss Amount:** `19,190.294396 USDT`
* **Consolidated Sink Balance:** `22,667.31934 USDT` (multi-victim pool)
* **Attack Vector:** Malicious `Approve` / Smart Contract Allowance Exploitation (`Verify20`)
* **Analyst:** Ilya Smirnov ([CyberGOAT-Sec](https://github.com/CyberGOAT-Sec))

---

## Root Cause Analysis (RCA)

1. **Initial Access & Persistence (Token Allowance):** Prior to the theft, the victim interacted with a phishing dApp/interface and signed an unlimited `Approve` transaction granting `TLFvM1aWLyFzZTQEstke4FSsQyLESZ9h7s` (`VerifyAccount`) permission to spend TRC-20 USDT on their behalf.
2. **Delayed Execution:** Because `Approve` permissions persist on-chain until explicitly revoked, the attacker did not need the victim to sign a transaction at the moment of theft.
3. **Unauthorized Drain (`Verify20`):** On `2026-11-20 13:26:21 UTC`, the attacker's operator address (`THZqMMQBNT6NzYcTTMMSyq1HN15yBNRWC2`) triggered method `Verify20` on `VerifyAccount`, executing `transferFrom` logic to drain `19,190.294396 USDT`.

---

## Attack & Fund Flow Timeline (UTC)

| Timestamp (UTC) | Block | Event / Hop | From | To | Amount | Tx Hash |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-11-20 13:26:21` | `88169028` | **Initial Drain** (`Verify20` call) | `Victim_Wallet [REDACTED]` | `TBwBUB4... [Aggregator]` | `19,190.294396 USDT` | `b054d835b652dd3dabae4962d5e045939d4da8decfe2777ca9e7338c81aa0709` |
| `2026-11-20` – `2026-11-21` | — | **Multi-Victim Pooling** | Multiple Victim Wallets | `TBwBUB4... [Aggregator]` | `+3,477.024944 USDT` | Multiple on-chain transfers |
| `2026-11-21 17:34:45` | `88202788` | **Consolidation (Hop 2)** | `TBwBUB4... [Aggregator]` | `TCdMDax... [Sink / Cold Staging]` | `22,667.31934 USDT` | `11eac15ad2b27ed7bba3831715699f52352d233707a47c960dd257cc1596c20f` |

### Key Analytical Observations
* **Batching Infrastructure:** Intermediate address `TBwBUB4...` acted as a collector aggregating smaller drains (`300–1,600 USDT`) alongside the primary `19,190.29 USDT` theft before sweeping the combined balance.
* **Unactivated Sink Strategy:** The destination wallet (`TCdMDax...`) holds `22,667.31934 USDT` while remaining unactivated (`0 TRX` balance). Attackers frequently park funds in unactivated addresses as cold staging vaults—preventing outbound movement until a batch cash-out window is ready and avoiding immediate AML alerting on CEX deposit addresses.

---

## Containment, Remediation & Escalation Actions

1. **Wallet Containment:** Audited active token approvals on the victim's wallet, revoked malicious contract allowances (`VerifyAccount`), and migrated remaining operations to a clean, isolated address.
2. **Evidence & Compliance Package:** Compiled a bilingual (RU/EN) forensic report containing UTC timestamps, block heights, transaction hashes, and fund-flow graphs.
3. **CEX & Issuer Escalation:** Submitted abuse/compliance freeze requests to major centralized exchanges (Bybit, Binance, OKX, HTX, etc.) and prepared a formal Law Enforcement freeze request package for Tether Limited (`Blacklist` escalation) backed by an official police report.
4. **Continuous Monitoring:** Established live on-chain monitoring on the sink address to detect any inbound `TRX` funding (an indicator of imminent cash-out).

---

## Краткое резюме (RU)

**20 ноября 2026 года в 13:26:21 UTC** с некастодиального кошелька в сети TRON было несанкционированно списано **19 190,294396 USDT (TRC-20)**.

В ходе форензик-анализа установлено, что утечки сид-фразы или приватного ключа **не было**. Злоумышленник проэксплуатировал ранее выданное вредоносное разрешение смарт-контракта (`Approve`) через контракт `VerifyAccount` (`TLFvM1aWLyFzZTQEstke4FSsQyLESZ9h7s`) и вызов метода `Verify20` с адреса `THZqMMQBNT6NzYcTTMMSyq1HN15yBNRWC2`. Похищенные средства были объединены с активами других пострадавших на промежуточном адресе-агрегаторе и переведены на неактивированный кошелёк-отстойник (`0 TRX` на балансе).

**Выполненные действия в рамках реагирования:**
* Проведён аудит активных разрешений скомпрометированного кошелька и выполнен отзыв вредоносных прав доступа (`Revoke`).
* Сформирован двуязычный отчёт (RU/EN) с полной хронологией в UTC, хэшами транзакций и графом движения средств.
* Подготовлен пакет документов для комплаенс-служб криптобирж, правоохранительных органов и эмитента токена (Tether Limited) с целью блокировки конечного адреса до вывода средств.
