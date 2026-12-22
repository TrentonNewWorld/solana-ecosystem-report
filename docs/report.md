# Solana Ecosystem Report

_Generated 2026-12-22T21:03:54Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-22T21:03:54Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.94s |
| Snapshots in history | 815 |
| Anomalies flagged | 4 (1 critical) |

## At a glance

- The network is processing **2,732 non-vote TPS** (2,732 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.217s**.
- **641 active validators** (49 delinquent, holding 0.027% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $59.65** (+4.55% over 24h), market cap $35.56B.
- **DeFi TVL $3.94B** (+1.04% 7d, -15.15% 30d), against $12.46B of stablecoins settled on Solana.
- **$956.14M of DEX volume in 24h** across 160 protocols, generating $5.64M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🔴 critical | Delinquent validators | 49 | 14 +/- 7.413 (median of last 814) | Delinquent validators is 49, 4.7 robust standard deviations above its recent median of 14 (+250.0%). |
| 🟠 warning | SOL price | 59.65 | $102 +/- $12 (median of last 807) | SOL price is $60, 3.6 robust standard deviations below its recent median of $102 (-41.5%). |
| 🟠 warning | DeFi TVL | 3939910272 | $5,843,064,513 +/- $607,411,506 (median of last 813) | DeFi TVL is $3,939,910,272, 3.1 robust standard deviations below its recent median of $5,843,064,513 (-32.6%). |
| 🟠 warning | Stablecoin supply | 12463638611.96 | $15,606,474,772 +/- $846,124,024 (median of last 814) | Stablecoin supply is $12,463,638,612, 3.7 robust standard deviations below its recent median of $15,606,474,772 (-20.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1122 (8.90% complete) |
| Slot | 38,463 of 432,000 in epoch |
| Absolute slot | 484,742,463 |
| Block height | 462,743,777 |
| Lifetime transactions | 572,370,578,734 |
| TPS (now / mean / peak) | 2,844 / 2,732 / 3,655 |
| True TPS, non-vote (now / mean) | 2,844 / 2,732 |
| Slot time (mean / worst) | 0.217s / 0.223s |

Epoch 1122 has **393,537 slots remaining**, about **23h 43m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 641 / 49 (7.10% delinquent) |
| Total stake | 416,281,809 SOL |
| Delinquent stake | 113,597 SOL (0.027%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.02% / 25.03% |
| Commission (mean / median) | 13.39% / 5% |
| Zero-commission validators | 207 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,724,183 | 4.018% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,297,727 | 3.915% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,071,957 | 2.660% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,439,983 | 2.508% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,876,489 | 2.373% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,256,642 | 2.224% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,918,133 | 2.142% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,112,296 | 1.949% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,942,384 | 1.668% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,544,999 | 1.572% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `SyNdica7qx3njeVKNgXvV7KC1NjPYNS4fyb3NxgevLH` | 30,166 | 483,407,999 |
| `1oH9rfyrbKoP7ucJ1Zr2HLHmDU8N6G1G6dEuruFsSqy` | 25,703 | 483,407,999 |
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,066 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,561 | 481,068,629 |
| `9Ptvk2gRREDBhfxHuCtDZ4S18Tqqg2HTFxh2twR4MZ7T` | 4,100 | 0 |
| `Ec55BotYhWgC3xRmZ2UpuJvyySwxZeUrvEDPrxxG7r9B` | 3,787 | 483,415,948 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,259 | 479,039,127 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,898 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,530 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $59.65 | +4.55% 24h ↑ |
| Market cap | $35.56B | |
| Spot volume 24h | $2.48B | |
| DeFi TVL | $3.94B | -2.08% 1d / +1.04% 7d / -15.15% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.46B | |
| Stablecoin supply (all pegs) | $12.57B | |
| DEX volume 24h | $956.14M | +11.12% 1d |
| DEX volume 7d / 30d | $6.99B / $36.94B | |
| Fees + app revenue 24h | $5.64M | +8.03% 1d |
| Circulating supply | 596,472,915 SOL (93.24% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Raydium AMM | $147.59M | 15.44% |
| Orca DEX | $137.43M | 14.37% |
| Deriverse | $116.95M | 12.23% |
| PumpSwap | $109.62M | 11.46% |
| BisonFi | $102.19M | 10.69% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-22 |
| SIMD-676 | [Clarify v5 commission selection in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/790) | 2026-12-22 |
| SIMD-675 | [SIMD-0675: Geo-Aware Leader Schedule](https://github.com/solana-foundation/solana-improvement-documents/pull/675) | 2026-12-21 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-21 |
| SIMD-602 | [withdraw SIMD-0602](https://github.com/solana-foundation/solana-improvement-documents/pull/745) _(draft)_ | 2026-12-21 |
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-503 | [SIMD-0503: Static Sysvars](https://github.com/solana-foundation/solana-improvement-documents/pull/503) | 2026-12-10 |
| SIMD-568 | [SIMD-0568: Deprecate Precompiles](https://github.com/solana-foundation/solana-improvement-documents/pull/568) | 2026-12-08 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-22T21:03:54Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -44.48% |
| DeFi TVL | $5.94B | $3.94B | -33.72% |
| Stablecoin supply | $15.97B | $12.46B | -21.98% |
| DEX volume 24h | $3.63B | $956.14M | -73.67% |
| Mean TPS | 3,288 | 2,732 | -16.89% |
| Active validators | 689 | 641 | -6.97% |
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
