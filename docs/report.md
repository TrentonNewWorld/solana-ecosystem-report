# Solana Ecosystem Report

_Generated 2026-12-30T18:44:00Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-30T18:44:00Z` |
| Sources healthy | 8 of 8 |
| Collection time | 8.72s |
| Snapshots in history | 865 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **3,488 non-vote TPS** (3,488 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.216s**.
- **637 active validators** (56 delinquent, holding 0.038% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $58.91** (+0.10% over 24h), market cap $35.16B.
- **DeFi TVL $4.06B** (+0.85% 7d, -12.43% 30d), against $12.28B of stablecoins settled on Solana.
- **$1.14B of DEX volume in 24h** across 160 protocols, generating $6.29M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | True TPS (non-vote) | 3487.7 | 1.82e+03 tx/s +/- 509 tx/s (median of last 864) | True TPS (non-vote) is 3.49e+03 tx/s, 3.3 robust standard deviations above its recent median of 1.82e+03 tx/s (+92.0%). |
| 🟠 warning | Delinquent validators | 56 | 16 +/- 10.38 (median of last 864) | Delinquent validators is 56, 3.9 robust standard deviations above its recent median of 16 (+250.0%). |
| 🟠 warning | SOL price | 58.91 | $102 +/- $14 (median of last 857) | SOL price is $59, 3.0 robust standard deviations below its recent median of $102 (-42.0%). |
| 🟠 warning | Stablecoin supply | 12282201912.69 | $15,555,583,034 +/- $1,003,771,098 (median of last 864) | Stablecoin supply is $12,282,201,913, 3.3 robust standard deviations below its recent median of $15,555,583,034 (-21.0%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.2 |
| Current epoch | 1129 (39.45% complete) |
| Slot | 170,443 of 432,000 in epoch |
| Absolute slot | 487,898,443 |
| Block height | 465,897,248 |
| Lifetime transactions | 573,664,766,765 |
| TPS (now / mean / peak) | 3,055 / 3,488 / 4,598 |
| True TPS, non-vote (now / mean) | 3,055 / 3,488 |
| Slot time (mean / worst) | 0.216s / 0.223s |

Epoch 1129 has **261,557 slots remaining**, about **15h 41m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 637 / 56 (8.08% delinquent) |
| Total stake | 417,168,761 SOL |
| Delinquent stake | 159,889 SOL (0.038%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.14% / 25.27% |
| Commission (mean / median) | 13.75% / 5% |
| Zero-commission validators | 205 |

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
| `kyvvvkDpDCtSxQMPhzRhmv14DgUBVEGGzn8Dnb8ircP` | 87,361 | 487,567,327 |
| `BSGMtRHy9qvsPbUKtT8yqd7nNqn2urTcSMVUgzj9zJVd` | 23,381 | 487,828,588 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 21,965 | 475,213,698 |
| `BULKEEKf9Hjy4nwCthjzheEk4joH23LLXttAHjqEZmB2` | 5,413 | 487,295,999 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,706 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,249 | 479,039,127 |
| `DzPT1ZWDeURdTj38QBSceWnrpYFxZRBLPRXmUgHVDAGR` | 2,390 | 487,295,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,795 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $58.91 | +0.10% 24h ↑ |
| Market cap | $35.16B | |
| Spot volume 24h | $1.59B | |
| DeFi TVL | $4.06B | -0.21% 1d / +0.85% 7d / -12.43% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.28B | |
| Stablecoin supply (all pegs) | $12.39B | |
| DEX volume 24h | $1.14B | -5.72% 1d |
| DEX volume 7d / 30d | $7.97B / $36.91B | |
| Fees + app revenue 24h | $6.29M | +5.42% 1d |
| Circulating supply | 596,855,624 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $156.77M | 13.75% |
| PumpSwap | $133.17M | 11.68% |
| Raydium AMM | $132.70M | 11.64% |
| BisonFi | $112.66M | 9.88% |
| Meteora DLMM | $87.04M | 7.64% |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-30T18:44:00Z | Change |
|---|---|---|---|
| SOL price | $107 | $59 | -45.17% |
| DeFi TVL | $5.94B | $4.06B | -31.69% |
| Stablecoin supply | $15.97B | $12.28B | -23.11% |
| DEX volume 24h | $3.63B | $1.14B | -68.62% |
| Mean TPS | 3,288 | 3,488 | +6.09% |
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
