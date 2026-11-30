# Solana Ecosystem Report

_Generated 2026-11-30T04:31:18Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-11-30T04:31:18Z` |
| Sources healthy | 8 of 8 |
| Collection time | 6.98s |
| Snapshots in history | 718 |
| Anomalies flagged | 3 (1 critical) |

## At a glance

- The network is processing **1,424 non-vote TPS** (1,424 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.213s**.
- **652 active validators** (18 delinquent, holding 0.032% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $71.78** (+2.20% over 24h), market cap $42.53B.
- **DeFi TVL $4.60B** (-0.32% 7d, -15.57% 30d), against $12.52B of stablecoins settled on Solana.
- **$862.41M of DEX volume in 24h** across 147 protocols, generating $5.45M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Stablecoin supply | 12519205662.87 | $15,750,826,464 +/- $626,322,681 (median of last 717) | Stablecoin supply is $12,519,205,663, 5.2 robust standard deviations below its recent median of $15,750,826,464 (-20.5%). |
| 🟠 warning | SOL price | 71.78 | $103 +/- $9 (median of last 710) | SOL price is $72, 3.5 robust standard deviations below its recent median of $103 (-30.4%). |
| 🟠 warning | DeFi TVL | 4602457452 | $5,885,641,675 +/- $405,537,924 (median of last 716) | DeFi TVL is $4,602,457,452, 3.2 robust standard deviations below its recent median of $5,885,641,675 (-21.8%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.4.2 |
| Current epoch | 1100 (99.14% complete) |
| Slot | 428,287 of 432,000 in epoch |
| Absolute slot | 475,628,287 |
| Block height | 453,640,550 |
| Lifetime transactions | 568,970,443,744 |
| TPS (now / mean / peak) | 1,247 / 1,424 / 1,972 |
| True TPS, non-vote (now / mean) | 1,247 / 1,424 |
| Slot time (mean / worst) | 0.213s / 0.219s |

Epoch 1100 has **3,713 slots remaining**, about **13m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 652 / 18 (2.69% delinquent) |
| Total stake | 424,119,684 SOL |
| Delinquent stake | 134,306 SOL (0.032%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 3.97% / 24.92% |
| Commission (mean / median) | 13.19% / 5.0% |
| Zero-commission validators | 216 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,823,496 | 3.967% | 0% |
| 2 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 15,950,856 | 3.761% | 7% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 12,438,404 | 2.933% | 0% |
| 4 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 10,241,092 | 2.415% | 0% |
| 5 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 9,932,550 | 2.342% | 10% |
| 6 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 9,634,649 | 2.272% | 5% |
| 7 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,309,263 | 2.195% | 7% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,050,098 | 1.898% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,973,945 | 1.644% | 0% |
| 10 | `CvSb7wdQAFpHuSpTYTJnX5SYH4hCfQ9VuGnqrKaKwycB` | 6,347,251 | 1.497% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `6XPxXV2VZMNqSquPUF3bjnGt5u8R884A9UVYS6jv8g5f` | 35,467 | 474,335,999 |
| `sShosKd6uA5c1ZpVMxdsE6do13TLRWSMYsXbSMmNC77` | 35,049 | 475,199,999 |
| `DrKHZXtuGhuYbe5MfigvCXR7VFd3u2wxepXei8m2GsDE` | 30,394 | 473,471,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 25,135 | 475,213,698 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 3,090 | 473,903,999 |
| `DG6fVEB2Qy1jntvHVPui3R12CMqcwNNnjYPYdsbQ9ACP` | 2,295 | 473,749,295 |
| `Rn3ERP5cLVcB4oWRZpoujk5VRPM7SLrM2txPVHGYwn2` | 2,238 | 326,553,475 |
| `MJnfCZPZFDjKVMDSiNAug4gdeURDM1CpJQtFyL23NL9` | 304 | 0 |
| `EMVmh5hF6LT1sZM9G7dEX1bykRYEymWY2vtE7QHBBAW6` | 124 | 472,608,648 |
| `46mwXQRqWwj8Jp4ZR2tL1Yr3Snm99xDfKUs5jz7hLmEK` | 86 | 474,288,935 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $71.78 | +2.20% 24h ↑ |
| Market cap | $42.53B | |
| Spot volume 24h | $2.36B | |
| DeFi TVL | $4.60B | +1.12% 1d / -0.32% 7d / -15.57% 30d |
| TVL 90-day peak | $6.59B | |
| Stablecoin supply (USD peg) | $12.52B | |
| Stablecoin supply (all pegs) | $12.60B | |
| DEX volume 24h | $862.41M | +6.92% 1d |
| DEX volume 7d / 30d | $8.02B / $43.13B | |
| Fees + app revenue 24h | $5.45M | -0.40% 1d |
| Circulating supply | 592,485,239 SOL (92.81% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| PumpSwap | $169.32M | 19.63% |
| Orca DEX | $157.51M | 18.26% |
| Raydium AMM | $101.13M | 11.73% |
| pump.fun | $85.45M | 9.91% |
| BisonFi | $66.24M | 7.68% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-11-29 |
| SIMD-709 | [SIMD-0709: Process for SIMDs that add cryptographic syscalls](https://github.com/solana-foundation/solana-improvement-documents/pull/709) | 2026-11-26 |
| - | [template: encourage authors to drill into details](https://github.com/solana-foundation/solana-improvement-documents/pull/737) | 2026-11-25 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-11-25 |
| SIMD-646 | [SIMD-0646: Disable legacy and v0 transaction formats](https://github.com/solana-foundation/solana-improvement-documents/pull/646) _(draft)_ | 2026-11-25 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-11-24 |
| - | [rewards: Use live block commission collector](https://github.com/solana-foundation/solana-improvement-documents/pull/700) | 2026-11-24 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-11-24 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-11-30T04:31:18Z | Change |
|---|---|---|---|
| SOL price | $107 | $72 | -33.19% |
| DeFi TVL | $5.94B | $4.60B | -22.58% |
| Stablecoin supply | $15.97B | $12.52B | -21.63% |
| DEX volume 24h | $3.63B | $862.41M | -76.26% |
| Mean TPS | 3,288 | 1,424 | -56.68% |
| Active validators | 689 | 652 | -5.37% |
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
