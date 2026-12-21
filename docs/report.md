# Solana Ecosystem Report

_Generated 2026-12-21T00:22:22Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-21T00:22:22Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.99s |
| Snapshots in history | 804 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,425 non-vote TPS** (1,425 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.215s**.
- **640 active validators** (47 delinquent, holding 0.056% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.22** (-1.35% over 24h), market cap $35.29B.
- **DeFi TVL $4.03B** (+0.53% 7d, -15.42% 30d), against $12.40B of stablecoins settled on Solana.
- **$855.19M of DEX volume in 24h** across 159 protocols, generating $5.14M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 47 | 14 +/- 7.413 (median of last 803) | Delinquent validators is 47, 4.5 robust standard deviations above its recent median of 14 (+235.7%). |
| 🟠 warning | SOL price | 59.22 | $102 +/- $12 (median of last 796) | SOL price is $59, 3.7 robust standard deviations below its recent median of $102 (-42.0%). |
| 🟠 warning | DeFi TVL | 4025780976 | $5,847,633,696 +/- $597,232,459 (median of last 802) | DeFi TVL is $4,025,780,976, 3.1 robust standard deviations below its recent median of $5,847,633,696 (-31.2%). |
| 🟠 warning | Stablecoin supply | 12395641627.24 | $15,616,244,960 +/- $829,893,236 (median of last 803) | Stablecoin supply is $12,395,641,627, 3.9 robust standard deviations below its recent median of $15,616,244,960 (-20.6%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1120 (36.92% complete) |
| Slot | 159,514 of 432,000 in epoch |
| Absolute slot | 483,999,514 |
| Block height | 462,001,083 |
| Lifetime transactions | 572,094,145,162 |
| TPS (now / mean / peak) | 1,193 / 1,425 / 2,112 |
| True TPS, non-vote (now / mean) | 1,193 / 1,425 |
| Slot time (mean / worst) | 0.215s / 0.221s |

Epoch 1120 has **272,486 slots remaining**, about **16h 16m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 640 / 47 (6.84% delinquent) |
| Total stake | 413,469,221 SOL |
| Delinquent stake | 230,795 SOL (0.056%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.04% / 25.20% |
| Commission (mean / median) | 13.69% / 5.0% |
| Zero-commission validators | 205 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,693,080 | 4.037% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,293,916 | 3.941% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,080,303 | 2.680% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,425,377 | 2.521% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,986,984 | 2.415% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,214,016 | 2.228% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,955,737 | 2.166% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,065,415 | 1.951% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,935,059 | 1.677% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,553,987 | 1.585% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 78,257 | 483,407,999 |
| `4Q1khZnsdtNyQjUCpYPBDYyogui8b9x1MWtKNdaPiJdv` | 69,341 | 483,839,999 |
| `SyNdica7qx3njeVKNgXvV7KC1NjPYNS4fyb3NxgevLH` | 30,182 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,074 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,561 | 481,068,629 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,785 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,272 | 479,039,127 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 2,182 | 473,903,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.22 | -1.35% 24h ↓ |
| Market cap | $35.29B | |
| Spot volume 24h | $1.82B | |
| DeFi TVL | $4.03B | -0.07% 1d / +0.53% 7d / -15.42% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.40B | |
| Stablecoin supply (all pegs) | $12.50B | |
| DEX volume 24h | $855.19M | -15.71% 1d |
| DEX volume 7d / 30d | $6.83B / $38.37B | |
| Fees + app revenue 24h | $5.14M | -20.51% 1d |
| Circulating supply | 595,913,260 SOL (93.17% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $130.67M | 15.28% |
| BisonFi | $106.44M | 12.45% |
| PumpSwap | $100.89M | 11.80% |
| Raydium AMM | $96.02M | 11.23% |
| pump.fun | $74.97M | 8.77% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-781 | [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) | 2026-12-20 |
| SIMD-784 | [SIMD-0784: Increase TxV1/TxV2 Size Limit to 12288 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/784) | 2026-12-20 |
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-20 |
| SIMD-759 | [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) | 2026-12-20 |
| SIMD-782 | [SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) | 2026-12-20 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-18 |
| SIMD-558 | [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) | 2026-12-18 |

### Recent Agave validator releases

| Tag | Release | Published |
|---|---|---|
| [`v4.5.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.1) | Release v4.5.1 | 2026-12-16 |
| [`v4.5.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0) | Release v4.5.0 | 2026-12-08 |
| [`v5.0.0-alpha.2`](https://github.com/anza-xyz/agave/releases/tag/v5.0.0-alpha.2) | Release v5.0.0-alpha.2 | 2026-12-08 |
| [`v4.5.0-rc.1`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.1) | Release v4.5.0-rc.1 | 2026-11-27 |
| [`v4.4.2`](https://github.com/anza-xyz/agave/releases/tag/v4.4.2) | Release v4.4.2 | 2026-11-27 |
| [`v4.5.0-rc.0`](https://github.com/anza-xyz/agave/releases/tag/v4.5.0-rc.0) | Release v4.5.0-rc.0 | 2026-11-25 |

## Trend since first snapshot

| Metric | 2026-08-28T06:17:33Z | 2026-12-21T00:22:22Z | Change |
|---|---|---|---|
| SOL price | $107 | $59 | -44.88% |
| DeFi TVL | $5.94B | $4.03B | -32.28% |
| Stablecoin supply | $15.97B | $12.40B | -22.40% |
| DEX volume 24h | $3.63B | $855.19M | -76.45% |
| Mean TPS | 3,288 | 1,425 | -56.66% |
| Active validators | 689 | 640 | -7.11% |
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
