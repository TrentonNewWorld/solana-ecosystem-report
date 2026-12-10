# Solana Ecosystem Report

_Generated 2026-12-10T18:57:45Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-10T18:57:45Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.35s |
| Snapshots in history | 754 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **2,332 non-vote TPS** (2,332 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **637 active validators** (38 delinquent, holding 0.021% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.04** (-5.50% over 24h), market cap $35.06B.
- **DeFi TVL $4.08B** (-12.64% 7d, -20.18% 30d), against $12.85B of stablecoins settled on Solana.
- **$1.32B of DEX volume in 24h** across 154 protocols, generating $6.25M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 38 | 14 +/- 7.413 (median of last 753) | Delinquent validators is 38, 3.2 robust standard deviations above its recent median of 14 (+171.4%). |
| 🟠 warning | SOL price | 59.04 | $103 +/- $10 (median of last 746) | SOL price is $59, 4.3 robust standard deviations below its recent median of $103 (-42.5%). |
| 🟠 warning | DeFi TVL | 4075740759 | $5,869,289,988 +/- $505,012,435 (median of last 752) | DeFi TVL is $4,075,740,759, 3.6 robust standard deviations below its recent median of $5,869,289,988 (-30.6%). |
| 🟠 warning | Stablecoin supply | 12849226800.83 | $15,680,865,820 +/- $743,645,706 (median of last 753) | Stablecoin supply is $12,849,226,801, 3.8 robust standard deviations below its recent median of $15,680,865,820 (-18.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1110 (89.94% complete) |
| Slot | 388,560 of 432,000 in epoch |
| Absolute slot | 479,908,560 |
| Block height | 457,916,377 |
| Lifetime transactions | 570,619,880,675 |
| TPS (now / mean / peak) | 1,576 / 2,332 / 4,416 |
| True TPS, non-vote (now / mean) | 1,576 / 2,332 |
| Slot time (mean / worst) | 0.215s / 0.221s |

Epoch 1110 has **43,440 slots remaining**, about **2h 35m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 38 (5.63% delinquent) |
| Total stake | 413,706,092 SOL |
| Delinquent stake | 87,194 SOL (0.021%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.95% / 25.03% |
| Commission (mean / median) | 13.55% / 5% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,329,808 | 3.947% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,203,185 | 3.917% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,479,220 | 2.775% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,197,784 | 2.465% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,103,111 | 2.442% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,931,992 | 2.159% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,901,117 | 2.152% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,947,829 | 1.921% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 7,006,837 | 1.694% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,438,151 | 1.556% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,329 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,154 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 11,505 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,533 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 538 | 478,653,331 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 489 | 477,001,832 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.04 | -5.50% 24h ↓ |
| Market cap | $35.06B | |
| Spot volume 24h | $3.37B | |
| DeFi TVL | $4.08B | -1.69% 1d / -12.64% 7d / -20.18% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.85B | |
| Stablecoin supply (all pegs) | $12.95B | |
| DEX volume 24h | $1.32B | +27.09% 1d |
| DEX volume 7d / 30d | $12.11B / $44.40B | |
| Fees + app revenue 24h | $6.25M | +7.62% 1d |
| Circulating supply | 593,920,718 SOL (92.94% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $231.70M | 17.58% |
| PumpSwap | $188.94M | 14.34% |
| Raydium AMM | $171.83M | 13.04% |
| Meteora DLMM | $154.71M | 11.74% |
| BisonFi | $135.29M | 10.27% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-10 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |
| SIMD-326 | [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) | 2026-12-09 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-09 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-10T18:57:45Z | Change |
|---|---|---|---|
| SOL price | $107 | $59 | -45.05% |
| DeFi TVL | $5.94B | $4.08B | -31.44% |
| Stablecoin supply | $15.97B | $12.85B | -19.56% |
| DEX volume 24h | $3.63B | $1.32B | -63.71% |
| Mean TPS | 3,288 | 2,332 | -29.07% |
| Active validators | 689 | 637 | -7.55% |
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
