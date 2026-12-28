# Solana Ecosystem Report

_Generated 2026-12-28T19:58:23Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-28T19:58:23Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.95s |
| Snapshots in history | 854 |
| Anomalies flagged | 3 (0 critical) |

## At a glance

- The network is processing **2,120 non-vote TPS** (2,120 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **639 active validators** (54 delinquent, holding 0.010% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.17** (-3.21% over 24h), market cap $35.30B.
- **DeFi TVL $4.03B** (+0.13% 7d, -13.56% 30d), against $12.25B of stablecoins settled on Solana.
- **$806.95M of DEX volume in 24h** across 161 protocols, generating $5.08M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 54 | 15 +/- 8.895 (median of last 853) | Delinquent validators is 54, 4.4 robust standard deviations above its recent median of 15 (+260.0%). |
| 🟠 warning | SOL price | 59.17 | $102 +/- $13 (median of last 846) | SOL price is $59, 3.2 robust standard deviations below its recent median of $102 (-41.8%). |
| 🟠 warning | Stablecoin supply | 12252285471.16 | $15,563,942,172 +/- $983,520,522 (median of last 853) | Stablecoin supply is $12,252,285,471, 3.4 robust standard deviations below its recent median of $15,563,942,172 (-21.3%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1127 (59.48% complete) |
| Slot | 256,974 of 432,000 in epoch |
| Absolute slot | 487,120,974 |
| Block height | 465,120,070 |
| Lifetime transactions | 573,278,194,593 |
| TPS (now / mean / peak) | 2,497 / 2,120 / 2,734 |
| True TPS, non-vote (now / mean) | 2,497 / 2,120 |
| Slot time (mean / worst) | 0.216s / 0.222s |

Epoch 1127 has **175,026 slots remaining**, about **10h 30m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 639 / 54 (7.79% delinquent) |
| Total stake | 416,794,076 SOL |
| Delinquent stake | 41,361 SOL (0.010%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.13% / 25.21% |
| Commission (mean / median) | 13.58% / 5% |
| Zero-commission validators | 205 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,230,478 | 4.134% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,299,722 | 3.911% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,346,919 | 2.722% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,451,857 | 2.508% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,886,366 | 2.372% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,169,867 | 2.200% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,970,865 | 2.152% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,156,652 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,950,995 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,606,114 | 1.585% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,974 | 475,213,698 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,706 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,254 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `7qTwituXJJ5dtUwBZXjMNgtAyXJbx3X8V4B9gXFRjK9d` | 1,467 | 484,255,508 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 1,366 | 473,903,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 750 | 481,068,629 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.17 | -3.21% 24h ↓ |
| Market cap | $35.30B | |
| Spot volume 24h | $1.65B | |
| DeFi TVL | $4.03B | -0.55% 1d / +0.13% 7d / -13.56% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.25B | |
| Stablecoin supply (all pegs) | $12.36B | |
| DEX volume 24h | $806.95M | -11.14% 1d |
| DEX volume 7d / 30d | $8.02B / $36.33B | |
| Fees + app revenue 24h | $5.08M | -4.61% 1d |
| Circulating supply | 596,746,353 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $146.36M | 18.14% |
| Raydium AMM | $121.79M | 15.09% |
| Deriverse | $117.51M | 14.56% |
| PumpSwap | $99.53M | 12.33% |
| Manifest Trade | $86.52M | 10.72% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-792 | [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) | 2026-12-26 |
| SIMD-385 | [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) | 2026-12-25 |
| SIMD-433 | [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) | 2026-12-25 |
| SIMD-791 | [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) | 2026-12-25 |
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

| Metric | 2026-08-28T06:17:33Z | 2026-12-28T19:58:23Z | Change |
|---|---|---|---|
| SOL price | $107 | $59 | -44.93% |
| DeFi TVL | $5.94B | $4.03B | -32.23% |
| Stablecoin supply | $15.97B | $12.25B | -23.30% |
| DEX volume 24h | $3.63B | $806.95M | -77.78% |
| Mean TPS | 3,288 | 2,120 | -35.53% |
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
