# Solana Ecosystem Report

_Generated 2026-12-25T17:56:52Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-25T17:56:52Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.16s |
| Snapshots in history | 833 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **1,897 non-vote TPS** (1,897 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **637 active validators** (53 delinquent, holding 0.075% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $60.75** (-0.27% over 24h), market cap $36.26B.
- **DeFi TVL $4.10B** (+4.82% 7d, -10.33% 30d), against $12.28B of stablecoins settled on Solana.
- **$1.42B of DEX volume in 24h** across 161 protocols, generating $5.68M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 53 | 15 +/- 8.895 (median of last 832) | Delinquent validators is 53, 4.3 robust standard deviations above its recent median of 15 (+253.3%). |
| 🟠 warning | SOL price | 60.75 | $102 +/- $12 (median of last 825) | SOL price is $61, 3.3 robust standard deviations below its recent median of $102 (-40.3%). |
| 🟠 warning | Stablecoin supply | 12278196527.22 | $15,590,519,341 +/- $913,624,441 (median of last 832) | Stablecoin supply is $12,278,196,527, 3.6 robust standard deviations below its recent median of $15,590,519,341 (-21.2%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1124 (74.16% complete) |
| Slot | 320,370 of 432,000 in epoch |
| Absolute slot | 485,888,370 |
| Block height | 463,888,603 |
| Lifetime transactions | 572,788,343,788 |
| TPS (now / mean / peak) | 1,914 / 1,897 / 2,411 |
| True TPS, non-vote (now / mean) | 1,914 / 1,897 |
| Slot time (mean / worst) | 0.217s / 0.224s |

Epoch 1124 has **111,630 slots remaining**, about **6h 43m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 53 (7.68% delinquent) |
| Total stake | 416,606,916 SOL |
| Delinquent stake | 314,472 SOL (0.075%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.13% / 25.16% |
| Commission (mean / median) | 13.77% / 5% |
| Zero-commission validators | 203 |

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
| `H2tJNyMHnRF6ahCQLQ1sSycM4FGchymuzyYzUqKEuydk` | 247,787 | 485,692,067 |
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 25,218 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,024 | 475,213,698 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,707 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,467 | 484,255,508 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,456 | 473,903,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $60.75 | -0.27% 24h ↓ |
| Market cap | $36.26B | |
| Spot volume 24h | $2.41B | |
| DeFi TVL | $4.10B | +1.89% 1d / +4.82% 7d / -10.33% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.28B | |
| Stablecoin supply (all pegs) | $12.39B | |
| DEX volume 24h | $1.42B | +13.75% 1d |
| DEX volume 7d / 30d | $7.79B / $36.80B | |
| Fees + app revenue 24h | $5.68M | -11.17% 1d |
| Circulating supply | 596,582,201 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Manifest Trade | $186.55M | 13.18% |
| PumpSwap | $170.37M | 12.04% |
| Orca DEX | $164.68M | 11.64% |
| Raydium AMM | $135.97M | 9.61% |
| BisonFi | $127.72M | 9.03% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-385 | [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) | 2026-12-25 |
| SIMD-433 | [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) | 2026-12-25 |
| SIMD-791 | [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) | 2026-12-25 |
| SIMD-792 | [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) | 2026-12-25 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) | 2026-12-24 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-25T17:56:52Z | Change |
|---|---|---|---|
| SOL price | $107 | $61 | -43.46% |
| DeFi TVL | $5.94B | $4.10B | -31.08% |
| Stablecoin supply | $15.97B | $12.28B | -23.14% |
| DEX volume 24h | $3.63B | $1.42B | -61.04% |
| Mean TPS | 3,288 | 1,897 | -42.30% |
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
