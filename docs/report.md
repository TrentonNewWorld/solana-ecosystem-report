# Solana Ecosystem Report

_Generated 2026-12-01T23:46:47Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-01T23:46:47Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.08s |
| Snapshots in history | 723 |
| Anomalies flagged | 2 (1 critical) |

## At a glance

- The network is processing **2,808 non-vote TPS** (2,808 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **648 active validators** (25 delinquent, holding 0.098% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $72.47** (-0.22% over 24h), market cap $42.94B.
- **DeFi TVL $4.69B** (+1.26% 7d, -13.25% 30d), against $12.34B of stablecoins settled on Solana.
- **$1.24B of DEX volume in 24h** across 149 protocols, generating $7.02M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 12335490563.74 | $15,736,758,758 +/- $651,511,452 (median of last 722) | Stablecoin supply is $12,335,490,564, 5.2 robust standard deviations below its recent median of $15,736,758,758 (-21.6%). |
| 🟠 warning | SOL price | 72.47 | $103 +/- $9 (median of last 715) | SOL price is $72, 3.3 robust standard deviations below its recent median of $103 (-29.7%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1102 (67.45% complete) |
| Slot | 291,377 of 432,000 in epoch |
| Absolute slot | 476,355,377 |
| Block height | 454,367,023 |
| Lifetime transactions | 569,251,766,281 |
| TPS (now / mean / peak) | 2,694 / 2,808 / 3,805 |
| True TPS, non-vote (now / mean) | 2,694 / 2,808 |
| Slot time (mean / worst) | 0.215s / 0.22s |

Epoch 1102 has **140,623 slots remaining**, about **8h 23m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 648 / 25 (3.71% delinquent) |
| Total stake | 423,074,741 SOL |
| Delinquent stake | 415,307 SOL (0.098%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.98% / 24.87% |
| Commission (mean / median) | 13.27% / 5.0% |
| Zero-commission validators | 213 |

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
| `3r5ZXC1yFqMmk8VwDdUJbEdPmZ8KZvEkzd5ThEYRetTk` | 129,216 | 476,294,772 |
| `76nwV8zz8tLz97SBRXH6uwHvgHXtqJDLQfF66jZhQ857` | 93,911 | 475,631,999 |
| `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` | 35,467 | 474,335,999 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 34,865 | 475,199,999 |
| `DrKHZXtuGhuYbe5MfigvCXR7VFd3u2wxepXei8m2GsDE` | 30,400 | 476,063,999 |
| `MicobSZgB9CZNvmnFSYbEtMjy7CUui5o6P3XoGTwZC5` | 29,212 | 475,735,457 |
| `8LMatbjxgUW1S7CyuBhGk89BC9vhRzCRLwtXbyJru4Qi` | 28,772 | 476,181,040 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 24,567 | 475,213,698 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `DG6fVEB2Qy1jntvHVPui3R12CMqcwNNnjYPYdsbQ9ACP` | 2,265 | 473,749,295 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $72.47 | -0.22% 24h ↓ |
| Market cap | $42.94B | |
| Spot volume 24h | $2.44B | |
| DeFi TVL | $4.69B | +2.29% 1d / +1.26% 7d / -13.25% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $12.34B | |
| Stablecoin supply (all pegs) | $12.42B | |
| DEX volume 24h | $1.24B | +29.73% 1d |
| DEX volume 7d / 30d | $7.87B / $44.01B | |
| Fees + app revenue 24h | $7.02M | +20.87% 1d |
| Circulating supply | 592,595,218 SOL (92.81% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $215.56M | 17.40% |
| Raydium AMM | $157.38M | 12.70% |
| PumpSwap | $140.89M | 11.37% |
| BisonFi | $126.27M | 10.19% |
| Meteora DLMM | $121.64M | 9.82% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |
| SIMD-676 | [SIMD-0676: On-Chain Epoch Stakes](https://github.com/solana-foundation/solana-improvement-documents/pull/676) | 2026-12-01 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-01 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) _(draft)_ | 2026-12-01 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-01T23:46:47Z | Change |
|---|---|---|---|
| SOL price | $107 | $72 | -32.55% |
| DeFi TVL | $5.94B | $4.69B | -21.06% |
| Stablecoin supply | $15.97B | $12.34B | -22.78% |
| DEX volume 24h | $3.63B | $1.24B | -65.89% |
| Mean TPS | 3,288 | 2,808 | -14.58% |
| Active validators | 689 | 648 | -5.95% |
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
