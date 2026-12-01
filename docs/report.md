# Solana Ecosystem Report

_Generated 2026-12-01T12:18:04Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-01T12:18:04Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.56s |
| Snapshots in history | 722 |
| Anomalies flagged | 2 (1 critical) |

## At a glance

- The network is processing **1,075 non-vote TPS** (1,075 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.213s**.
- **649 active validators** (24 delinquent, holding 0.061% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $73.74** (+3.79% over 24h), market cap $43.70B.
- **DeFi TVL $4.69B** (+1.18% 7d, -13.31% 30d), against $12.40B of stablecoins settled on Solana.
- **$1.18B of DEX volume in 24h** across 147 protocols, generating $6.97M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 12404383503.2 | $15,737,308,567 +/- $650,406,792 (median of last 721) | Stablecoin supply is $12,404,383,503, 5.1 robust standard deviations below its recent median of $15,737,308,567 (-21.2%). |
| 🟠 warning | SOL price | 73.74 | $103 +/- $9 (median of last 714) | SOL price is $74, 3.2 robust standard deviations below its recent median of $103 (-28.4%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1102 (22.86% complete) |
| Slot | 98,745 of 432,000 in epoch |
| Absolute slot | 476,162,745 |
| Block height | 454,174,600 |
| Lifetime transactions | 569,163,849,893 |
| TPS (now / mean / peak) | 1,182 / 1,075 / 1,350 |
| True TPS, non-vote (now / mean) | 1,182 / 1,075 |
| Slot time (mean / worst) | 0.213s / 0.218s |

Epoch 1102 has **333,255 slots remaining**, about **19h 43m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 649 / 24 (3.57% delinquent) |
| Total stake | 423,074,741 SOL |
| Delinquent stake | 257,319 SOL (0.061%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.98% / 24.87% |
| Commission (mean / median) | 13.09% / 5% |
| Zero-commission validators | 214 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,824,278 | 3.977% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,023,997 | 3.788% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,718,694 | 2.770% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,144,356 | 2.398% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,949,988 | 2.352% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,630,848 | 2.276% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,171,707 | 2.168% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,054,971 | 1.904% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,976,304 | 1.649% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,743,436 | 1.594% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `76nwV8zz8tLz97SBRXH6uwHvgHXtqJDLQfF66jZhQ857` | 93,911 | 475,631,999 |
| `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` | 35,467 | 474,335,999 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,865 | 475,199,999 |
| `DrKHZXtuGhuYbe5MfigvCXR7VFd3u2wxepXei8m2GsDE` | 30,400 | 476,063,999 |
| `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` | 29,212 | 475,735,457 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,567 | 475,213,698 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `DG6fVEB2Qy1jntvHVPui3R12CMqcwNNnjYPYdsbQ9ACP` | 2,265 | 473,749,295 |
| `Rn3ERP5cLVcB4oWRZpoujk5VRPM7SLrM2txPVHGYwn2` | 2,238 | 326,553,475 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $73.74 | +3.79% 24h ↑ |
| Market cap | $43.70B | |
| Spot volume 24h | $2.54B | |
| DeFi TVL | $4.69B | +2.21% 1d / +1.18% 7d / -13.31% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $12.40B | |
| Stablecoin supply (all pegs) | $12.49B | |
| DEX volume 24h | $1.18B | +24.03% 1d |
| DEX volume 7d / 30d | $7.73B / $43.70B | |
| Fees + app revenue 24h | $6.97M | +20.13% 1d |
| Circulating supply | 592,595,454 SOL (92.81% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $206.88M | 17.47% |
| PumpSwap | $140.89M | 11.89% |
| Raydium AMM | $127.38M | 10.75% |
| BisonFi | $126.27M | 10.66% |
| pump.fun | $100.18M | 8.46% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-674 | [VoteStateV5: updates to break dependency on SIMD-0674](https://github.com/solana-foundation/solana-improvement-documents/pull/740) | 2026-12-01 |
| SIMD-741 | [SIMD-0741: Remove Transaction V0](https://github.com/solana-foundation/solana-improvement-documents/pull/741) | 2026-12-01 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) _(draft)_ | 2026-12-01 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |
| SIMD-326 | [Amend SIMD-0326: define BLS signer indices](https://github.com/solana-foundation/solana-improvement-documents/pull/727) | 2026-11-30 |
| SIMD-83 | [amend SIMD-0083: Update feature identifier in relax entry constraints proposal](https://github.com/solana-foundation/solana-improvement-documents/pull/691) | 2026-11-30 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-11-30 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-11-30 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-01T12:18:04Z | Change |
|---|---|---|---|
| SOL price | $107 | $74 | -31.37% |
| DeFi TVL | $5.94B | $4.69B | -21.11% |
| Stablecoin supply | $15.97B | $12.40B | -22.35% |
| DEX volume 24h | $3.63B | $1.18B | -67.39% |
| Mean TPS | 3,288 | 1,075 | -67.30% |
| Active validators | 689 | 649 | -5.81% |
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
