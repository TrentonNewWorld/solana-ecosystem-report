# Solana Ecosystem Report

_Generated 2026-12-31T00:40:47Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-31T00:40:47Z` |
| Sources healthy | 8 of 8 |
| Collection time | 10.91s |
| Snapshots in history | 867 |
| Anomalies flagged | 2 (0 critical) |

## At a glance

- The network is processing **2,820 non-vote TPS** (2,820 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **636 active validators** (57 delinquent, holding 0.125% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $61.07** (+2.68% over 24h), market cap $36.45B.
- **DeFi TVL $4.06B** (+0.80% 7d, -12.47% 30d), against $12.22B of stablecoins settled on Solana.
- **$1.15B of DEX volume in 24h** across 160 protocols, generating $6.14M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 57 | 16 +/- 10.38 (median of last 866) | Delinquent validators is 57, 4.0 robust standard deviations above its recent median of 16 (+256.2%). |
| 🟠 warning | Stablecoin supply | 12222053265.0 | $15,554,166,688 +/- $1,006,679,196 (median of last 866) | Stablecoin supply is $12,222,053,265, 3.3 robust standard deviations below its recent median of $15,554,166,688 (-21.4%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1129 (62.34% complete) |
| Slot | 269,312 of 432,000 in epoch |
| Absolute slot | 487,997,312 |
| Block height | 465,996,028 |
| Lifetime transactions | 573,725,952,535 |
| TPS (now / mean / peak) | 3,570 / 2,820 / 4,457 |
| True TPS, non-vote (now / mean) | 3,570 / 2,820 |
| Slot time (mean / worst) | 0.216s / 0.225s |

Epoch 1129 has **162,688 slots remaining**, about **9h 45m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 636 / 57 (8.23% delinquent) |
| Total stake | 417,168,761 SOL |
| Delinquent stake | 520,291 SOL (0.125%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.14% / 25.27% |
| Commission (mean / median) | 13.93% / 5.0% |
| Zero-commission validators | 203 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 17,255,460 | 4.136% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,295,537 | 3.906% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,624,551 | 2.787% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,514,097 | 2.520% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,891,075 | 2.371% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,178,527 | 2.200% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,907,105 | 2.135% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,165,666 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,956,577 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,610,882 | 1.585% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `56mmGosputQbHZS8S8gAz7Twza4UiHHK7r7uy6tpHbtp` | 360,402 | 487,994,640 |
| `kyvvvkDpDCtSxQMPhzRhmv14DgUBVEGGzn8Dnb8ircP` | 87,361 | 487,567,327 |
| `BSGMtRHy9qvsPbUKtT8yqd7nNqn2urTcSMVUgzj9zJVd` | 23,381 | 487,828,588 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,965 | 475,213,698 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,413 | 487,295,999 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,706 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,249 | 479,039,127 |
| `DzPT1ZWDeURdTj38QBSceWnrpYFxZRBLPRXmUgHVDAGR` | 2,390 | 487,295,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $61.07 | +2.68% 24h ↑ |
| Market cap | $36.45B | |
| Spot volume 24h | $2.05B | |
| DeFi TVL | $4.06B | -0.26% 1d / +0.80% 7d / -12.47% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.22B | |
| Stablecoin supply (all pegs) | $12.33B | |
| DEX volume 24h | $1.15B | +0.74% 1d |
| DEX volume 7d / 30d | $7.19B / $36.13B | |
| Fees + app revenue 24h | $6.14M | -2.43% 1d |
| Circulating supply | 596,851,788 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $164.95M | 14.36% |
| Raydium AMM | $146.13M | 12.72% |
| PumpSwap | $133.17M | 11.60% |
| BisonFi | $112.66M | 9.81% |
| Meteora DLMM | $87.04M | 7.58% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| - | [SIMD-XXXX: Native Signer Policy](https://github.com/solana-foundation/solana-improvement-documents/pull/798) _(draft)_ | 2026-12-30 |
| SIMD-792 | [SIMD-0792: Message Hash Entry Leaves](https://github.com/solana-foundation/solana-improvement-documents/pull/792) | 2026-12-26 |
| SIMD-385 | [SIMD-0385: document two sanitization rules for v1 transactions](https://github.com/solana-foundation/solana-improvement-documents/pull/794) | 2026-12-25 |
| SIMD-433 | [Mark SIMD-0433, 0449, 0460, 0500, 0512 and 0599 as Activated](https://github.com/solana-foundation/solana-improvement-documents/pull/793) | 2026-12-25 |
| SIMD-791 | [SIMD-0791: Increase TxV1 and TxV2 Size Limit to 12 KiB](https://github.com/solana-foundation/solana-improvement-documents/pull/791) | 2026-12-25 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) | 2026-12-24 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-31T00:40:47Z | Change |
|---|---|---|---|
| SOL price | $107 | $61 | -43.16% |
| DeFi TVL | $5.94B | $4.06B | -31.71% |
| Stablecoin supply | $15.97B | $12.22B | -23.49% |
| DEX volume 24h | $3.63B | $1.15B | -68.38% |
| Mean TPS | 3,288 | 2,820 | -14.21% |
| Active validators | 689 | 636 | -7.69% |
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
