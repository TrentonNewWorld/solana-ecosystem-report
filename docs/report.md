# Solana Ecosystem Report

_Generated 2026-12-11T09:52:31Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-11T09:52:31Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.91s |
| Snapshots in history | 756 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,463 non-vote TPS** (1,463 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **636 active validators** (42 delinquent, holding 0.020% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.22** (-4.18% over 24h), market cap $34.00B.
- **DeFi TVL $3.99B** (-11.03% 7d, -21.39% 30d), against $12.75B of stablecoins settled on Solana.
- **$1.16B of DEX volume in 24h** across 154 protocols, generating $5.88M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 42 | 14 +/- 7.413 (median of last 755) | Delinquent validators is 42, 3.8 robust standard deviations above its recent median of 14 (+200.0%). |
| 🟠 warning | SOL price | 57.22 | $103 +/- $10 (median of last 748) | SOL price is $57, 4.4 robust standard deviations below its recent median of $103 (-44.2%). |
| 🟠 warning | DeFi TVL | 3994785832 | $5,869,030,768 +/- $507,999,202 (median of last 754) | DeFi TVL is $3,994,785,832, 3.7 robust standard deviations below its recent median of $5,869,030,768 (-31.9%). |
| 🟠 warning | Stablecoin supply | 12750613778.09 | $15,680,043,889 +/- $745,362,441 (median of last 755) | Stablecoin supply is $12,750,613,778, 3.9 robust standard deviations below its recent median of $15,680,043,889 (-18.7%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1111 (47.86% complete) |
| Slot | 206,735 of 432,000 in epoch |
| Absolute slot | 480,158,735 |
| Block height | 458,166,347 |
| Lifetime transactions | 570,713,482,047 |
| TPS (now / mean / peak) | 1,362 / 1,463 / 2,093 |
| True TPS, non-vote (now / mean) | 1,362 / 1,463 |
| Slot time (mean / worst) | 0.215s / 0.221s |

Epoch 1111 has **225,265 slots remaining**, about **13h 27m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 42 (6.19% delinquent) |
| Total stake | 412,165,877 SOL |
| Delinquent stake | 82,369 SOL (0.020%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.96% / 25.10% |
| Commission (mean / median) | 13.41% / 5.0% |
| Zero-commission validators | 207 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,336,394 | 3.964% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,316,860 | 3.959% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,404,734 | 2.767% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,173,284 | 2.468% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,966,167 | 2.418% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 8,978,085 | 2.178% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,949,201 | 2.171% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 7,984,247 | 1.937% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,909,490 | 1.676% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,449,307 | 1.565% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,345 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,151 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 6,519 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,532 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 538 | 478,653,331 |
| `F1wBgGku883aGGCQYMQFR4PmdJ7faej3qKSk8xGCycP7` | 489 | 477,001,832 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.22 | -4.18% 24h ↓ |
| Market cap | $34.00B | |
| Spot volume 24h | $2.35B | |
| DeFi TVL | $3.99B | -6.15% 1d / -11.03% 7d / -21.39% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.75B | |
| Stablecoin supply (all pegs) | $12.85B | |
| DEX volume 24h | $1.16B | -11.92% 1d |
| DEX volume 7d / 30d | $10.16B / $43.63B | |
| Fees + app revenue 24h | $5.88M | -5.93% 1d |
| Circulating supply | 594,180,753 SOL (92.98% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $186.49M | 16.06% |
| Meteora DLMM | $154.71M | 13.33% |
| BisonFi | $135.29M | 11.65% |
| PumpSwap | $125.18M | 10.78% |
| Raydium AMM | $119.49M | 10.29% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-11 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-11T09:52:31Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.74% |
| DeFi TVL | $5.94B | $3.99B | -32.80% |
| Stablecoin supply | $15.97B | $12.75B | -20.18% |
| DEX volume 24h | $3.63B | $1.16B | -68.04% |
| Mean TPS | 3,288 | 1,463 | -55.49% |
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
