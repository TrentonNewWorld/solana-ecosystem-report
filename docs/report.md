# Solana Ecosystem Report

_Generated 2026-12-21T11:14:31Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-21T11:14:31Z` |
| Sources healthy | 8 of 8 |
| Collection time | 7.68s |
| Snapshots in history | 807 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,155 non-vote TPS** (1,155 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **642 active validators** (45 delinquent, holding 0.056% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $57.89** (-2.97% over 24h), market cap $34.51B.
- **DeFi TVL $4.00B** (-0.22% 7d, -13.06% 30d), against $12.38B of stablecoins settled on Solana.
- **$882.10M of DEX volume in 24h** across 159 protocols, generating $5.21M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 45 | 14 +/- 7.413 (median of last 806) | Delinquent validators is 45, 4.2 robust standard deviations above its recent median of 14 (+221.4%). |
| 🟠 warning | SOL price | 57.89 | $102 +/- $12 (median of last 799) | SOL price is $58, 3.8 robust standard deviations below its recent median of $102 (-43.2%). |
| 🟠 warning | DeFi TVL | 3997941547 | $5,846,487,732 +/- $600,007,517 (median of last 805) | DeFi TVL is $3,997,941,547, 3.1 robust standard deviations below its recent median of $5,846,487,732 (-31.6%). |
| 🟠 warning | Stablecoin supply | 12378336729.35 | $15,614,660,768 +/- $834,815,560 (median of last 806) | Stablecoin supply is $12,378,336,729, 3.9 robust standard deviations below its recent median of $15,614,660,768 (-20.7%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1120 (78.78% complete) |
| Slot | 340,322 of 432,000 in epoch |
| Absolute slot | 484,180,322 |
| Block height | 462,181,876 |
| Lifetime transactions | 572,148,160,275 |
| TPS (now / mean / peak) | 1,058 / 1,155 / 1,461 |
| True TPS, non-vote (now / mean) | 1,058 / 1,155 |
| Slot time (mean / worst) | 0.216s / 0.225s |

Epoch 1120 has **91,678 slots remaining**, about **5h 30m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 642 / 45 (6.55% delinquent) |
| Total stake | 413,469,221 SOL |
| Delinquent stake | 230,702 SOL (0.056%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.04% / 25.20% |
| Commission (mean / median) | 13.97% / 5.0% |
| Zero-commission validators | 204 |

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
| SOL price | $57.89 | -2.97% 24h ↓ |
| Market cap | $34.51B | |
| Spot volume 24h | $1.98B | |
| DeFi TVL | $4.00B | -1.64% 1d / -0.22% 7d / -13.06% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.38B | |
| Stablecoin supply (all pegs) | $12.48B | |
| DEX volume 24h | $882.10M | +3.15% 1d |
| DEX volume 7d / 30d | $6.70B / $37.03B | |
| Fees + app revenue 24h | $5.21M | +4.38% 1d |
| Circulating supply | 595,913,111 SOL (93.17% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $148.15M | 16.79% |
| PumpSwap | $130.26M | 14.77% |
| Raydium AMM | $109.32M | 12.39% |
| BisonFi | $106.44M | 12.07% |
| pump.fun | $72.25M | 8.19% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-782 | [SIMD-0782: Q-Day Cutover and Two-Stage Recovery Verify](https://github.com/solana-foundation/solana-improvement-documents/pull/782) | 2026-12-21 |
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-21 |
| SIMD-788 | [SIMD-0788: SHAKE256 Syscall](https://github.com/solana-foundation/solana-improvement-documents/pull/788) | 2026-12-21 |
| SIMD-781 | [SIMD-0781: PQ Witness Separation and Byte-Weighted Fees](https://github.com/solana-foundation/solana-improvement-documents/pull/781) | 2026-12-20 |
| SIMD-784 | [SIMD-0784: Increase TxV1/TxV2 Size Limit to 12288 Bytes](https://github.com/solana-foundation/solana-improvement-documents/pull/784) | 2026-12-20 |
| SIMD-759 | [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) | 2026-12-20 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-18 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-21T11:14:31Z | Change |
|---|---|---|---|
| SOL price | $107 | $58 | -46.12% |
| DeFi TVL | $5.94B | $4.00B | -32.75% |
| Stablecoin supply | $15.97B | $12.38B | -22.51% |
| DEX volume 24h | $3.63B | $882.10M | -75.71% |
| Mean TPS | 3,288 | 1,155 | -64.87% |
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
