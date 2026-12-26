# Solana Ecosystem Report

_Generated 2026-12-26T15:39:49Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-26T15:39:49Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.63s |
| Snapshots in history | 839 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **1,749 non-vote TPS** (1,749 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **637 active validators** (54 delinquent, holding 0.068% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.99** (-1.54% over 24h), market cap $35.79B.
- **DeFi TVL $4.07B** (+0.98% 7d, -12.10% 30d), against $12.35B of stablecoins settled on Solana.
- **$1.25B of DEX volume in 24h** across 161 protocols, generating $4.58M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 54 | 15 +/- 8.895 (median of last 838) | Delinquent validators is 54, 4.4 robust standard deviations above its recent median of 15 (+260.0%). |
| 🟠 warning | SOL price | 59.99 | $102 +/- $13 (median of last 831) | SOL price is $60, 3.3 robust standard deviations below its recent median of $102 (-41.1%). |
| 🟠 warning | Stablecoin supply | 12347495194.65 | $15,586,528,650 +/- $923,367,374 (median of last 838) | Stablecoin supply is $12,347,495,195, 3.5 robust standard deviations below its recent median of $15,586,528,650 (-20.8%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1125 (57.92% complete) |
| Slot | 250,215 of 432,000 in epoch |
| Absolute slot | 486,250,215 |
| Block height | 464,250,078 |
| Lifetime transactions | 572,920,332,845 |
| TPS (now / mean / peak) | 1,711 / 1,749 / 2,550 |
| True TPS, non-vote (now / mean) | 1,711 / 1,749 |
| Slot time (mean / worst) | 0.216s / 0.222s |

Epoch 1125 has **181,785 slots remaining**, about **10h 54m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 54 (7.81% delinquent) |
| Total stake | 416,799,548 SOL |
| Delinquent stake | 284,707 SOL (0.068%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.13% / 25.11% |
| Commission (mean / median) | 13.77% / 5% |
| Zero-commission validators | 203 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,201,335 | 4.127% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,294,941 | 3.910% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,146,122 | 2.674% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,434,028 | 2.503% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,883,305 | 2.371% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,060,603 | 2.174% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,942,295 | 2.145% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,147,841 | 1.955% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,949,443 | 1.667% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,595,915 | 1.583% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `H2tJNyMHnRF6ahCQLQ1sSycM4FGchymuzyYzUqKEuydk` | 243,271 | 485,692,067 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,023 | 475,213,698 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,706 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,254 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,467 | 484,255,508 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,405 | 473,903,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.99 | -1.54% 24h ↓ |
| Market cap | $35.79B | |
| Spot volume 24h | $1.43B | |
| DeFi TVL | $4.07B | -0.67% 1d / +0.98% 7d / -12.10% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.35B | |
| Stablecoin supply (all pegs) | $12.46B | |
| DEX volume 24h | $1.25B | -11.98% 1d |
| DEX volume 7d / 30d | $8.02B / $36.53B | |
| Fees + app revenue 24h | $4.58M | -15.16% 1d |
| Circulating supply | 596,636,964 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| PumpSwap | $229.47M | 18.42% |
| Orca DEX | $122.80M | 9.86% |
| BisonFi | $107.91M | 8.66% |
| Raydium AMM | $102.39M | 8.22% |
| Manifest Trade | $83.41M | 6.70% |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-26T15:39:49Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -44.16% |
| DeFi TVL | $5.94B | $4.07B | -31.56% |
| Stablecoin supply | $15.97B | $12.35B | -22.70% |
| DEX volume 24h | $3.63B | $1.25B | -65.70% |
| Mean TPS | 3,288 | 1,749 | -46.79% |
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
