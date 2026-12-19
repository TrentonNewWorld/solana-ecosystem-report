# Solana Ecosystem Report

_Generated 2026-12-19T06:08:33Z from live public sources. No API keys, no third-party packages._

| | |
|---|---|
| Snapshot | `2026-12-19T06:08:33Z` |
| Sources healthy | 8 of 8 |
| Collection time | 9.26s |
| Snapshots in history | 790 |
| Anomalies flagged | 4 (0 critical) |

## At a glance

- The network is processing **1,389 non-vote TPS** (1,389 TPS including consensus votes) over the last 60.0 minutes, at a mean slot time of **0.218s**.
- **640 active validators** (44 delinquent, holding 0.012% of stake). It takes **18 validators** to control a third of stake — the liveness-halting threshold.
- **SOL at $60.14** (+8.12% over 24h), market cap $35.82B.
- **DeFi TVL $4.06B** (+1.51% 7d, -14.76% 30d), against $12.51B of stablecoins settled on Solana.
- **$1.07B of DEX volume in 24h** across 159 protocols, generating $6.36M in fees.

## Anomalies

| Severity | Metric | Observed | Expected | What it means |
|---|---|---|---|---|
| 🟠 warning | Delinquent validators | 44 | 14 +/- 7.413 (median of last 789) | Delinquent validators is 44, 4.0 robust standard deviations above its recent median of 14 (+214.3%). |
| 🟠 warning | SOL price | 60.14 | $102 +/- $11 (median of last 782) | SOL price is $60, 3.8 robust standard deviations below its recent median of $102 (-41.1%). |
| 🟠 warning | DeFi TVL | 4058691503 | $5,853,266,382 +/- $579,290,572 (median of last 788) | DeFi TVL is $4,058,691,503, 3.1 robust standard deviations below its recent median of $5,853,266,382 (-30.7%). |
| 🟠 warning | Stablecoin supply | 12505042566.59 | $15,643,594,506 +/- $794,139,142 (median of last 789) | Stablecoin supply is $12,505,042,567, 4.0 robust standard deviations below its recent median of $15,643,594,506 (-20.1%). |

## Network performance

| Metric | Value |
|---|---|
| RPC health | ok |
| Validator client version | 4.5.1 |
| Current epoch | 1118 (74.26% complete) |
| Slot | 320,790 of 432,000 in epoch |
| Absolute slot | 483,296,790 |
| Block height | 461,298,507 |
| Lifetime transactions | 571,881,484,248 |
| TPS (now / mean / peak) | 1,236 / 1,389 / 1,971 |
| True TPS, non-vote (now / mean) | 1,236 / 1,389 |
| Slot time (mean / worst) | 0.218s / 0.223s |

Epoch 1118 has **111,210 slots remaining**, about **6h 44m** at the current slot time.

## Validator set

| Metric | Value |
|---|---|
| Active / delinquent | 640 / 44 (6.43% delinquent) |
| Total stake | 413,000,497 SOL |
| Delinquent stake | 49,734 SOL (0.012%) |
| Nakamoto coefficient | 18 |
| Top 1 / top 10 stake share | 4.01% / 25.15% |
| Commission (mean / median) | 13.67% / 5.0% |
| Zero-commission validators | 206 |

### Top validators by stake

| # | Vote account | Stake (SOL) | Share | Commission |
|---|---|---|---|---|
| 1 | `CcaHc2L43ZWjwCHART3oZoJvHLAe9hzT2DJNUpBzoTN1` | 16,545,408 | 4.006% | 7% |
| 2 | `he1iusunGwqrNtafDtLdhsUQDFvo13z9sUa36PauBtk` | 16,296,380 | 3.946% | 0% |
| 3 | `3N7s9zXMZ4QqvHQR15t5GNHyqc89KduzMP7423eWiD5g` | 11,045,708 | 2.675% | 0% |
| 4 | `51JBzSTU5rAM8gLAVQKgp4WoZerQcSqWC7BitBzgUNAm` | 10,323,790 | 2.500% | 10% |
| 5 | `8GbwASqdpw4dVcwbWUxbHXMrjyQx2aKkoBR5H1GJF8iD` | 9,984,767 | 2.418% | 0% |
| 6 | `26pV97Ce83ZQ6Kz9XT4td8tdoUFPTng8Fb8gPyc53dJx` | 9,219,285 | 2.232% | 7% |
| 7 | `CatzoSMUkTRidT5DwBxAC2pEtnwMBTpkCepHkFgZDiqb` | 8,921,892 | 2.160% | 5% |
| 8 | `9QU2QSxhb24FUX3Tu2FpczXjpK3VYrvRudywSZaM29mF` | 8,082,196 | 1.957% | 7% |
| 9 | `DumiCKHVqoCQKD8roLApzR5Fit8qGV5fVQsJV9sTZk4a` | 6,932,650 | 1.679% | 0% |
| 10 | `DdCNGDpP7qMgoAy6paFzhhak2EeyCZcgjH7ak5u5v28m` | 6,523,885 | 1.580% | 5% |

### Delinquent validators (top by stake)

| Vote account | Stake (SOL) | Last vote slot |
|---|---|---|
| `1234LB7uvDC23rdCQoK8C3jNwnovUNyeKxz8wC3dghJ5` | 22,074 | 475,213,698 |
| `59k9CiZ7L1bpEivLrAtaMPMgw18syZ4RQsJUo3hbbj8x` | 12,562 | 481,068,629 |
| `A11pGbZDE8fPNZgiqDjoST6v3QMdhzZ3r8W5YahCKtS5` | 3,272 | 479,039,127 |
| `DqbRPQXbN8GDKWZkKiHnRjiSKPqE3rQaNgTPxdLGPDMK` | 2,465 | 473,903,999 |
| `6SF5cmEXFFEmnFd5BwM4J6NkZhh3WfPkgmqdoAGjLLPX` | 1,906 | 480,383,999 |
| `Node56Cr7y4Udym2vPt9DsRbWcBL29JivsGh2drpbKb` | 1,532 | 477,545,723 |
| `BzgTDU98GGMaq5RWkWcDLsX7W31VqRcEyNiukXzYV2Jd` | 1,518 | 478,655,999 |
| `3zH61eoL7aL626arSqKEbfsx2kPb6P3WFU9ERUWciPSq` | 905 | 315,605,349 |
| `3hhEWRNAVzqRjmF9hW5nYkrmDMxKKzGziE11Sg7yk3iX` | 664 | 476,055,053 |
| `xBLpiTwufjcuFCjbk4aCmFy7HUY5D9xy8L1EX2rBwmC` | 526 | 478,653,331 |

## Economics

| Metric | Value | Change |
|---|---|---|
| SOL price | $60.14 | +8.12% 24h ↑ |
| Market cap | $35.82B | |
| Spot volume 24h | $3.48B | |
| DeFi TVL | $4.06B | +3.84% 1d / +1.51% 7d / -14.76% 30d |
| TVL 90-day peak | $6.64B | |
| Stablecoin supply (USD peg) | $12.51B | |
| Stablecoin supply (all pegs) | $12.61B | |
| DEX volume 24h | $1.07B | +0.40% 1d |
| DEX volume 7d / 30d | $6.19B / $38.95B | |
| Fees + app revenue 24h | $6.36M | +3.81% 1d |
| Circulating supply | 595,703,281 SOL (93.15% of total) |

### DEX volume by protocol (24h)

| Protocol | Volume 24h | Share of chain |
|---|---|---|
| Orca DEX | $174.25M | 16.26% |
| Raydium AMM | $134.02M | 12.51% |
| BisonFi | $121.03M | 11.30% |
| Meteora DLMM | $112.10M | 10.46% |
| PumpSwap | $102.09M | 9.53% |

## Protocol roadmap

Read from the source of record rather than a hand-kept list, so it stays correct without anyone maintaining it: open pull requests against the Solana Improvement Documents repo are what the protocol is being *asked* to change, and Agave releases are what validators are actually being asked to *run*.

### Open SIMDs (most recently updated)

| SIMD | Proposal | Updated |
|---|---|---|
| - | [Bump the npm_and_yarn group across 1 directory with 5 updates](https://github.com/solana-foundation/solana-improvement-documents/pull/779) | 2026-12-19 |
| SIMD-759 | [Revert "SIMD-0759: Typed Transaction Signers (#759)"](https://github.com/solana-foundation/solana-improvement-documents/pull/778) | 2026-12-19 |
| SIMD-674 | [SIMD-0674: Validator Location Registration](https://github.com/solana-foundation/solana-improvement-documents/pull/674) | 2026-12-18 |
| SIMD-772 | [SIMD 0772: Post Quantum Consensus Safety](https://github.com/solana-foundation/solana-improvement-documents/pull/772) | 2026-12-18 |
| SIMD-558 | [Correct the SIMD-0558 leader lookup reference in SIMD-0676](https://github.com/solana-foundation/solana-improvement-documents/pull/777) | 2026-12-18 |
| SIMD-676 | [Amend SIMD-0676 to omit historical vote and root slots](https://github.com/solana-foundation/solana-improvement-documents/pull/768) | 2026-12-18 |
| SIMD-630 | [SIMD-0630: FLH Slot Time Compensation](https://github.com/solana-foundation/solana-improvement-documents/pull/630) | 2026-12-15 |
| SIMD-723 | [SIMD-0723: Remove Durable Nonces](https://github.com/solana-foundation/solana-improvement-documents/pull/723) | 2026-12-12 |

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

| Metric | 2026-08-28T06:17:33Z | 2026-12-19T06:08:33Z | Change |
|---|---|---|---|
| SOL price | $107 | $60 | -44.02% |
| DeFi TVL | $5.94B | $4.06B | -31.72% |
| Stablecoin supply | $15.97B | $12.51B | -21.72% |
| DEX volume 24h | $3.63B | $1.07B | -70.50% |
| Mean TPS | 3,288 | 1,389 | -57.76% |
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
