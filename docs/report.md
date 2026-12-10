# Solana Ecosystem Report

_Generated 2026-12-10T01:45:18Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-10T01:45:18Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.47s |
| Snapshots in history | 752 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,811 non-vote TPS** (1,811 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **636 active validators** (39 delinquent, holding 0.052% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $60.81** (+1.72% over 24h), market cap $36.12B.
- **DeFi TVL $4.34B** (-7.63% 7d, -15.61% 30d), against $13.24B of stablecoins settled on Solana.
- **$1.04B of DEX volume in 24h** across 154 protocols, generating $5.86M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 39 | 14 +/- 7.413 (median of last 751) | Delinquent validators is 39, 3.4 robust standard deviations above its recent median of 14 (+178.6%). |
| 🟠 warning | SOL price | 60.81 | $103 +/- $10 (median of last 744) | SOL price is $61, 4.1 robust standard deviations below its recent median of $103 (-40.8%). |
| 🟠 warning | DeFi TVL | 4343627914 | $5,869,681,354 +/- $502,648,822 (median of last 750) | DeFi TVL is $4,343,627,914, 3.0 robust standard deviations below its recent median of $5,869,681,354 (-26.0%). |
| 🟠 warning | Stablecoin supply | 13241533364.94 | $15,682,272,641 +/- $742,058,138 (median of last 751) | Stablecoin supply is $13,241,533,365, 3.3 robust standard deviations below its recent median of $15,682,272,641 (-15.6%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.0-rc.1 |
| Current epoch | 1110 (23.04% complete) |
| Slot | 99,529 of 432,000 in epoch |
| Absolute slot | 479,619,529 |
| Block height | 457,627,541 |
| Lifetime transactions | 570,521,050,289 |
| TPS (now / mean / peak) | 1,799 / 1,811 / 2,655 |
| True TPS, non-vote (now / mean) | 1,799 / 1,811 |
| Slot time (mean / worst) | 0.215s / 0.221s |

Epoch 1110 has **332,471 slots remaining**, about **19h 51m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 39 (5.78% delinquent) |
| Total stake | 413,706,092 SOL |
| Delinquent stake | 216,421 SOL (0.052%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.95% / 25.03% |
| Commission (mean / median) | 13.56% / 5.0% |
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
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,227 | 479,597,367 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 37,329 | 479,290,266 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,154 | 475,213,698 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 11,505 | 479,039,127 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 5,192 | 475,199,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,037 | 473,903,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,533 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 538 | 478,653,331 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $60.81 | +1.72% 24h ↑ |
| Market cap | $36.12B | |
| Spot volume 24h | $3.81B | |
| DeFi TVL | $4.34B | +5.71% 1d / -7.63% 7d / -15.61% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $13.24B | |
| Stablecoin supply (all pegs) | $13.34B | |
| DEX volume 24h | $1.04B | -27.83% 1d |
| DEX volume 7d / 30d | $11.96B / $44.58B | |
| Fees + app revenue 24h | $5.86M | -7.82% 1d |
| Circulating supply | 593,920,986 SOL (92.94% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $231.40M | 22.31% |
| Raydium AMM | $185.80M | 17.92% |
| Meteora DLMM | $140.87M | 13.58% |
| BisonFi | $119.30M | 11.50% |
| PumpSwap | $104.90M | 10.12% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-759 | [SIMD-0759: Typed Transaction Signers](https://github.com/solana-foundation/solana-improvement-documents/pull/759) | 2026-12-09 |
| SIMD-326 | [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) | 2026-12-09 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-09 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-10T01:45:18Z | Change |
|---|---|---|---|
| SOL price | $107 | $61 | -43.40% |
| DeFi TVL | $5.94B | $4.34B | -26.93% |
| Stablecoin supply | $15.97B | $13.24B | -17.11% |
| DEX volume 24h | $3.63B | $1.04B | -71.45% |
| Mean TPS | 3,288 | 1,811 | -44.92% |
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
