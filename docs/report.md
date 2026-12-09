# Solana Ecosystem Report

_Generated 2026-12-09T02:32:35Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-09T02:32:35Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.5s |
| Snapshots in history | 749 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,420 non-vote TPS** (1,420 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **636 active validators** (38 delinquent, holding 0.045% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.56** (-0.11% over 24h), market cap $35.38B.
- **DeFi TVL $4.14B** (-11.89% 7d, -19.51% 30d), against $13.02B of stablecoins settled on Solana.
- **$1.21B of DEX volume in 24h** across 153 protocols, generating $5.73M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 38 | 13 +/- 5.93 (median of last 748) | Delinquent validators is 38, 4.2 robust standard deviations above its recent median of 13 (+192.3%). |
| 🟠 warning | SOL price | 59.56 | $103 +/- $10 (median of last 741) | SOL price is $60, 4.3 robust standard deviations below its recent median of $103 (-42.0%). |
| 🟠 warning | DeFi TVL | 4143310225 | $5,872,057,718 +/- $497,485,100 (median of last 747) | DeFi TVL is $4,143,310,225, 3.5 robust standard deviations below its recent median of $5,872,057,718 (-29.4%). |
| 🟠 warning | Stablecoin supply | 13024120230.17 | $15,683,706,989 +/- $737,920,841 (median of last 748) | Stablecoin supply is $13,024,120,230, 3.6 robust standard deviations below its recent median of $15,683,706,989 (-17.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1109 (32.62% complete) |
| Slot | 140,903 of 432,000 in epoch |
| Absolute slot | 479,228,903 |
| Block height | 457,237,403 |
| Lifetime transactions | 570,385,806,420 |
| TPS (now / mean / peak) | 1,475 / 1,420 / 2,068 |
| True TPS, non-vote (now / mean) | 1,475 / 1,420 |
| Slot time (mean / worst) | 0.214s / 0.219s |

Epoch 1109 has **291,097 slots remaining**, about **17h 18m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 38 (5.64% delinquent) |
| Total stake | 412,795,475 SOL |
| Delinquent stake | 186,697 SOL (0.045%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.94% / 25.07% |
| Commission (mean / median) | 13.39% / 5.0% |
| Zero-commission validators | 209 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,257,790 | 3.938% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,202,296 | 3.925% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,349,123 | 2.749% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,218,770 | 2.476% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,157,192 | 2.461% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,023,233 | 2.186% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,889,432 | 2.153% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,941,890 | 1.924% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,033,699 | 1.704% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,421,685 | 1.556% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,226 | 476,394,437 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,177 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 18,750 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,533 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 538 | 478,653,331 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 490 | 477,001,832 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.56 | -0.11% 24h ↓ |
| Market cap | $35.38B | |
| Spot volume 24h | $2.66B | |
| DeFi TVL | $4.14B | +0.79% 1d / -11.89% 7d / -19.51% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $13.02B | |
| Stablecoin supply (all pegs) | $13.12B | |
| DEX volume 24h | $1.21B | -15.68% 1d |
| DEX volume 7d / 30d | $11.46B / $44.08B | |
| Fees + app revenue 24h | $5.73M | -8.13% 1d |
| Circulating supply | 593,866,220 SOL (92.94% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $178.93M | 14.77% |
| BisonFi | $165.22M | 13.64% |
| Meteora DLMM | $143.78M | 11.87% |
| Raydium AMM | $129.05M | 10.65% |
| PumpSwap | $104.90M | 8.66% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-09 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-09 |
| - | [Experimental Quantum Vault Documentation](https://github.com/solana-foundation/solana-improvement-documents/pull/760) | 2026-12-08 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-07 |
| - | [VoteStateV5: clarifications on when deserialization must fail](https://github.com/solana-foundation/solana-improvement-documents/pull/746) | 2026-12-03 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |
| [`v4.5.0-rc.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | Release v4.5.0-rc.0 | 2026-11-25 |
| [`v5.0.0-alpha.1`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | Release v5.0.0-alpha.1 | 2026-11-19 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-09T02:32:35Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -44.56% |
| DeFi TVL | $5.94B | $4.14B | -30.30% |
| Stablecoin supply | $15.97B | $13.02B | -18.47% |
| DEX volume 24h | $3.63B | $1.21B | -66.64% |
| Mean TPS | 3,288 | 1,420 | -56.82% |
| Active validators | 689 | 636 | -7.69% |
| Nakamoto coefficient | 18 | 18 | +0.00% |

## Data sources

| Source | Used for | Key required |
|---|---|---|
| `https://api.mainnet-beta.solana.com` (Solana JSON-RPC) | epoch, slots, TPS, slot time, supply, validator set | no |
| CoinGecko public API | SOL price, market cap, spot volume | no |
| DeFiLlama | DeFi TVL (90d series), DEX volume, chain fees | no |
| DeFiLlama stablecoins | stablecoin supply settled on Solana, by peg | no |
| GitHub public API | open SIMD proposals, Agave validator client releases | no |

Every request is a plain HTTPS GET/POST from `urllib` in the Python standard library. There are no API keys, no accounts and no third-party packages, so the pipeline runs on a bare `python:3-slim` image or a GitHub Actions runner with no setup step.

---

Report and dashboard regenerated automatically by [`solreport`](README.md). Snapshot history: `data/history.jsonl`.
