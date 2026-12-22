# Solana Ecosystem Report

_Generated 2026-12-22T12:37:53Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-22T12:37:53Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.15s |
| Snapshots in history | 812 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **1,431 non-vote TPS** (1,431 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **639 active validators** (49 delinquent, holding 0.114% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.46** (-0.50% over 24h), market cap $34.23B.
- **DeFi TVL $3.94B** (+1.16% 7d, -15.05% 30d), against $12.42B of stablecoins settled on Solana.
- **$956.14M of DEX volume in 24h** across 160 protocols, generating $5.64M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent validators | 49 | 14 +/- 7.413 (median of last 811) | Delinquent validators is 49, 4.7 robust standard deviations above its recent median of 14 (+250.0%). |
| 🟠 warning | SOL price | 57.46 | $102 +/- $12 (median of last 804) | SOL price is $57, 3.8 robust standard deviations below its recent median of $102 (-43.6%). |
| 🟠 warning | DeFi TVL | 3944626859 | $5,843,864,348 +/- $603,903,818 (median of last 810) | DeFi TVL is $3,944,626,859, 3.1 robust standard deviations below its recent median of $5,843,864,348 (-32.5%). |
| 🟠 warning | Stablecoin supply | 12421472091.58 | $15,609,885,396 +/- $841,107,176 (median of last 811) | Stablecoin supply is $12,421,472,092, 3.8 robust standard deviations below its recent median of $15,609,885,396 (-20.4%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1121 (76.52% complete) |
| Slot | 330,561 of 432,000 in epoch |
| Absolute slot | 484,602,561 |
| Block height | 462,603,912 |
| Lifetime transactions | 572,304,589,194 |
| TPS (now / mean / peak) | 1,561 / 1,431 / 1,965 |
| True TPS, non-vote (now / mean) | 1,561 / 1,431 |
| Slot time (mean / worst) | 0.217s / 0.225s |

Epoch 1121 has **101,439 slots remaining**, about **6h 6m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 49 (7.12% delinquent) |
| Total stake | 413,632,237 SOL |
| Delinquent stake | 469,823 SOL (0.114%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.04% / 25.21% |
| Commission (mean / median) | 13.86% / 5% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,705,804 | 4.039% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,293,659 | 3.939% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,068,164 | 2.676% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,432,151 | 2.522% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,988,496 | 2.415% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,239,145 | 2.234% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,932,400 | 2.160% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,104,879 | 1.959% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,939,401 | 1.678% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,563,335 | 1.587% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `dcntrKBwh8j5yL62Eg96Z5QjJWv3UXxMu4rqL82w6Cb` | 198,254 | 484,600,650 |
| `5K8qgC9nHzKHSSyo9fKLsMfYmavYdMgEaYx86cMmVKVv` | 119,271 | 484,600,150 |
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 68,498 | 483,407,999 |
| `SyNdica7qx3njeVKNgXvV7KC1NjPYNS4fyb3NxgevLH` | 30,174 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,066 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,561 | 481,068,629 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,785 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,558 | 473,903,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $57.46 | -0.50% 24h ↓ |
| Market cap | $34.23B | |
| Spot volume 24h | $1.98B | |
| DeFi TVL | $3.94B | -1.91% 1d / +1.16% 7d / -15.05% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.42B | |
| Stablecoin supply (all pegs) | $12.53B | |
| DEX volume 24h | $956.14M | +11.12% 1d |
| DEX volume 7d / 30d | $6.99B / $36.94B | |
| Fees + app revenue 24h | $5.64M | +8.01% 1d |
| Circulating supply | 595,967,958 SOL (93.17% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $138.70M | 14.51% |
| Raydium AMM | $122.73M | 12.84% |
| PumpSwap | $109.62M | 11.46% |
| BisonFi | $102.19M | 10.69% |
| Meteora DLMM | $89.33M | 9.34% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-22 |
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-22 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |
| SIMD-676 | [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) | 2026-12-21 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-21 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) _(draft)_ | 2026-12-21 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.2`](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | Release v4.5.2 | 2026-12-22 |
| [`v4.5.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | Release v4.5.1 | 2026-12-16 |
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-22T12:37:53Z | Change |
|---|---|---|---|
| SOL price | $107 | $57 | -46.52% |
| DeFi TVL | $5.94B | $3.94B | -33.64% |
| Stablecoin supply | $15.97B | $12.42B | -22.24% |
| DEX volume 24h | $3.63B | $956.14M | -73.67% |
| Mean TPS | 3,288 | 1,431 | -56.48% |
| Active validators | 689 | 639 | -7.26% |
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
