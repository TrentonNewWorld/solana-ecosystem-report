# Solana Ecosystem Report

_Generated 2026-12-24T23:47:39Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-24T23:47:39Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.61s |
| Snapshots in history | 828 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **2,060 non-vote TPS** (2,060 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **642 active validators** (48 delinquent, holding 0.016% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $61.32** (+3.78% over 24h), market cap $36.58B.
- **DeFi TVL $4.06B** (+5.38% 7d, -13.34% 30d), against $12.41B of stablecoins settled on Solana.
- **$1.24B of DEX volume in 24h** across 161 protocols, generating $6.42M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 48 | 15 +/- 8.895 (median of last 827) | Delinquent validators is 48, 3.7 robust standard deviations above its recent median of 15 (+220.0%). |
| 🟠 warning | SOL price | 61.32 | $102 +/- $12 (median of last 820) | SOL price is $61, 3.3 robust standard deviations below its recent median of $102 (-39.8%). |
| 🟠 warning | Stablecoin supply | 12413069909.05 | $15,594,092,956 +/- $887,837,160 (median of last 827) | Stablecoin supply is $12,413,069,909, 3.6 robust standard deviations below its recent median of $15,594,092,956 (-20.4%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1124 (4.17% complete) |
| Slot | 18,020 of 432,000 in epoch |
| Absolute slot | 485,586,020 |
| Block height | 463,586,557 |
| Lifetime transactions | 572,685,289,721 |
| TPS (now / mean / peak) | 1,711 / 2,060 / 3,248 |
| True TPS, non-vote (now / mean) | 1,711 / 2,060 |
| Slot time (mean / worst) | 0.217s / 0.225s |

Epoch 1124 has **413,980 slots remaining**, about **24h 57m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 642 / 48 (6.96% delinquent) |
| Total stake | 416,606,916 SOL |
| Delinquent stake | 66,627 SOL (0.016%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.13% / 25.16% |
| Commission (mean / median) | 14.09% / 5.0% |
| Zero-commission validators | 204 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,203,129 | 4.129% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,288,387 | 3.910% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,112,926 | 2.667% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,463,897 | 2.512% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,881,856 | 2.372% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,248,954 | 2.220% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,931,338 | 2.144% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,139,604 | 1.954% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,743 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,587,477 | 1.581% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 25,218 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,024 | 475,213,698 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,707 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,467 | 484,255,508 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,456 | 473,903,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $61.32 | +3.78% 24h ↑ |
| Market cap | $36.58B | |
| Spot volume 24h | $2.92B | |
| DeFi TVL | $4.06B | +0.78% 1d / +5.38% 7d / -13.34% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.41B | |
| Stablecoin supply (all pegs) | $12.53B | |
| DEX volume 24h | $1.24B | -14.10% 1d |
| DEX volume 7d / 30d | $7.45B / $36.85B | |
| Fees + app revenue 24h | $6.42M | +0.49% 1d |
| Circulating supply | 596,582,511 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Manifest Trade | $167.50M | 13.46% |
| Orca DEX | $161.45M | 12.98% |
| Raydium AMM | $146.86M | 11.80% |
| BisonFi | $127.23M | 10.23% |
| Deriverse | $122.39M | 9.84% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) | 2026-12-24 |
| SIMD-791 | [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) | 2026-12-23 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |
| SIMD-714 | [SIMD-0714: SIMD](https://github.com/solana-foundation/solana-improvement-documents/pull/714) | 2026-12-02 |
| - | [Entry timestamp](https://github.com/solana-foundation/solana-improvement-documents/pull/732) _(draft)_ | 2026-12-01 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v5.0.0-beta.0`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-beta.0) | Release v5.0.0-beta.0 | 2026-12-23 |
| [`v4.5.2`](https://github.com/anza-xyz/agave/releases/tag/v4.5.2) | Release v4.5.2 | 2026-12-22 |
| [`v4.5.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | Release v4.5.1 | 2026-12-16 |
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-24T23:47:39Z | Change |
|---|---|---|---|
| SOL price | $107 | $61 | -42.93% |
| DeFi TVL | $5.94B | $4.06B | -31.73% |
| Stablecoin supply | $15.97B | $12.41B | -22.29% |
| DEX volume 24h | $3.63B | $1.24B | -65.75% |
| Mean TPS | 3,288 | 2,060 | -37.34% |
| Active validators | 689 | 642 | -6.82% |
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
