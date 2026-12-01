# Solana Ecosystem Report

_Generated 2026-12-01T03:48:15Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-01T03:48:15Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.49s |
| Snapshots in history | 721 |
| Anomalies flagged | 2 (1 critical) |

## At a glance

- The network is processing **1,611 non-vote TPS** (1,611 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.214s**.
- **651 active validators** (22 delinquent, holding 0.073% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $73.86** (+2.38% over 24h), market cap $43.77B.
- **DeFi TVL $4.64B** (+0.07% 7d, -14.27% 30d), against $12.53B of stablecoins settled on Solana.
- **$1.08B of DEX volume in 24h** across 147 protocols, generating $6.52M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 12527162418.67 | $15,738,165,267 +/- $648,451,687 (median of last 720) | Stablecoin supply is $12,527,162,419, 5.0 robust standard deviations below its recent median of $15,738,165,267 (-20.4%). |
| 🟠 warning | SOL price | 73.86 | $103 +/- $9 (median of last 713) | SOL price is $74, 3.2 robust standard deviations below its recent median of $103 (-28.3%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1101 (89.76% complete) |
| Slot | 387,774 of 432,000 in epoch |
| Absolute slot | 476,019,774 |
| Block height | 454,031,745 |
| Lifetime transactions | 569,126,863,972 |
| TPS (now / mean / peak) | 1,528 / 1,611 / 2,173 |
| True TPS, non-vote (now / mean) | 1,528 / 1,611 |
| Slot time (mean / worst) | 0.214s / 0.22s |

Epoch 1101 has **44,226 slots remaining**, about **2h 37m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 651 / 22 (3.27% delinquent) |
| Total stake | 424,590,317 SOL |
| Delinquent stake | 311,739 SOL (0.073%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.03% / 25.05% |
| Commission (mean / median) | 13.22% / 5% |
| Zero-commission validators | 214 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 17,113,555 | 4.031% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,968,005 | 3.761% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,444,055 | 2.931% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,242,632 | 2.412% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,942,748 | 2.342% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,665,748 | 2.276% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,227,821 | 2.173% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,053,542 | 1.897% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,974,931 | 1.643% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,742,340 | 1.588% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` | 114,440 | 475,735,457 |
| `76nwV8zz8tLz97SBRXH6uwHvgHXtqJDLQfF66jZhQ857` | 93,687 | 475,631,999 |
| `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` | 35,467 | 474,335,999 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,957 | 475,199,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,948 | 475,213,698 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `DG6fVEB2Qy1jntvHVPui3R12CMqcwNNnjYPYdsbQ9ACP` | 2,265 | 473,749,295 |
| `Rn3ERP5cLVcB4oWRZpoujk5VRPM7SLrM2txPVHGYwn2` | 2,238 | 326,553,475 |
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 309 | 475,793,801 |
| `EMVmh5hF6LT1sZM9G7dEX1bykRYEymWY2vtE7QHBBAW6` | 124 | 472,608,648 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $73.86 | +2.38% 24h ↑ |
| Market cap | $43.77B | |
| Spot volume 24h | $2.48B | |
| DeFi TVL | $4.64B | +1.17% 1d / +0.07% 7d / -14.27% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $12.53B | |
| Stablecoin supply (all pegs) | $12.61B | |
| DEX volume 24h | $1.08B | +13.32% 1d |
| DEX volume 7d / 30d | $7.30B / $43.26B | |
| Fees + app revenue 24h | $6.52M | +12.41% 1d |
| Circulating supply | 592,540,251 SOL (92.81% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $197.80M | 18.28% |
| PumpSwap | $140.89M | 13.02% |
| Raydium AMM | $137.89M | 12.74% |
| BisonFi | $100.16M | 9.26% |
| Meteora DLMM | $82.18M | 7.59% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-645 | [SIMD-0645: SVM JIT intrinsics sol_multi3](https://github.com/solana-foundation/solana-improvement-documents/pull/645) | 2026-12-01 |
| SIMD-741 | [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) | 2026-12-01 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) _(draft)_ | 2026-12-01 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |
| SIMD-326 | [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) | 2026-11-30 |
| SIMD-674 | [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) | 2026-11-30 |
| SIMD-83 | [amend SIMD-0083: Update feature identifier in relax entry constraints proposal](https://github.com/solana-foundation/solana-improvement-documents/pull/691) | 2026-11-30 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-11-30 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |
| [`v4.5.0-rc.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | Release v4.5.0-rc.0 | 2026-11-25 |
| [`v5.0.0-alpha.1`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.1) | Release v5.0.0-alpha.1 | 2026-11-19 |
| [`v4.5.0-beta.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-beta.0) | Release v4.5.0-beta.0 | 2026-11-06 |
| [`v4.4.1`](https://github.com/anza-xyz/agave/releases/tag/v4.4.1) | Release v4.4.1 | 2026-11-05 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-01T03:48:15Z | Change |
|---|---|---|---|
| SOL price | $107 | $74 | -31.25% |
| DeFi TVL | $5.94B | $4.64B | -21.98% |
| Stablecoin supply | $15.97B | $12.53B | -21.58% |
| DEX volume 24h | $3.63B | $1.08B | -70.20% |
| Mean TPS | 3,288 | 1,611 | -50.99% |
| Active validators | 689 | 651 | -5.52% |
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
